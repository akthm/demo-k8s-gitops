# Keycloak: leave Bitnami and upgrade 26.3.3 → 26.8.4

Status (2026-12-31): Phase 1 code is on branch `keycloak-off-bitnami`. Nothing has been deployed.

## Found in the rehearsal on ATP

The 26.8.4 migration failed through `stagingdb_high` with `ORA-12838`, because that service runs DML in parallel. Use `stagingdb_tp` (changed in `values.oci-staging.yaml`, so it applies from window 1).

Retested through `stagingdb_tp` on a fresh copy of the schema: the upgrade to 26.8.4 completed and the pod became Ready.

## Verified locally (throwaway Oracle Free 23, not ATP, no real data)

- 26.3.3 image: fresh install, restart with `validate`, read-only filesystem, password login.
- Upgrade to 26.8.4 with `update`, then restart with `validate`.
- 26.3.3 **fails to start** on the upgraded schema (`ORA-00947`), so rollback needs the untouched copy.

## Decisions

| Topic | Choice | Why |
|---|---|---|
| Image | Own image built from `quay.io/keycloak/keycloak`, with the Oracle JARs baked in | No runtime download from Maven Central, no `postStart` copy hook |
| Manifests | Plain templates in `helm-charts/keycloak` | Few resources, no third-party chart to lose again |
| Sequence | Phase 1 changes packaging at 26.3.3. Phase 2 changes the version | A failure points to one cause |
| Upgrade safety | Upgrade a **copy** of the schema (`KEYCLOAK_V2`) | Rollback is a Git revert, with no database restore |
| Database | Stay on Oracle ATP | A database engine change is a separate project |

Alternatives: the Keycloak Operator has no first-class init containers (the wallet download would need `unsupported.podTemplate`). The codecentric `keycloakx` chart is a reasonable option if you prefer not to own templates (7.4.1 ships 26.8.3).

Not in this plan: moving clients out of the `master` realm, and the other Bitnami dependencies (see the end).

## 0. Pre-flight (no downtime)

Open, and required before window 1:

1. Confirm a working administrator login for `master`. If none is available, see [admin recovery](https://www.keycloak.org/server/bootstrap-admin-recovery).
2. Check the ATP version: `SELECT version_full FROM product_component_version;`. Keycloak lists 19c (19.3+) and 23.5+.
3. Check `DATABASECHANGELOG` is populated and `DATABASECHANGELOGLOCK` is unlocked.
4. Export client definitions (redirect URIs, web origins, post-logout URIs, token exchange settings) from every realm in use.
5. Confirm Argo CD and Grafana local admin logins work.
6. Read the 26.3.x and 26.4 sections of the [upgrading guide](https://www.keycloak.org/docs/latest/upgrading/index.html). They were not fully reviewed for this plan.

**Do not run `scripts/fix-keycloak-db.sql` or the "drop all tables" steps in the existing docs at any point.** They destroy realm and user data.

## 1. Build (no downtime)

Done on the branch:

- `images/keycloak/Dockerfile`: official image with `ojdbc17`, `orai18n` and `oraclepki` baked in, checksums pinned.
- `.github/workflows/keycloak-image.yaml`: builds `26.3.3-oracle` and `26.8.4-oracle` for `arm64`, pushes to `ghcr.io/akthm/keycloak`.
- `helm-charts/keycloak`: Bitnami dependency replaced by plain templates. The StatefulSet keeps the same immutable fields, so it updates in place. A server-side dry run against staging passes.
- `values.local.yaml`: `start-dev` with the embedded database and realm import. **Not run yet.**
- `values.oci-prod.yaml`: ported only. Autoscaling and hard anti-affinity were dropped; restore them before using prod.

Both images are published and publicly pullable. `values.yaml` pins the 26.3.3 digest; window 2 changes it to the 26.8.4 one.

### Rehearsal

1. As ATP `ADMIN`, create user `KEYCLOAK_REHEARSAL` with the same grants and quota as `KEYCLOAK`.
2. Copy the schema with Data Pump:

   ```bash
   expdp admin@stagingdb_high schemas=KEYCLOAK directory=DATA_PUMP_DIR dumpfile=kc_rehearsal.dmp logfile=kc_exp.log
   impdp admin@stagingdb_high directory=DATA_PUMP_DIR dumpfile=kc_rehearsal.dmp remap_schema=KEYCLOAK:KEYCLOAK_REHEARSAL logfile=kc_imp.log
   ```

3. Run the 26.8.4 image (about 1 GiB of memory; the nodes use about 81% of theirs) in a throwaway namespace against the copy, with no ingress (use port-forward) and migration strategy `update`. Set its hostname to the port-forward URL.
4. Check: migration completes, no invalid objects, row counts of `REALM`, `CLIENT` and `USER_ENTITY` match, admin login works. Wait for `/health/ready`, not the "started" log line: since 26.6 it appears before the migration ends. Note the duration to size the window.
5. Delete the namespace and drop the rehearsal user.

The copy holds real users and client secrets, and clients may be able to send mail. Keep it private and short-lived.

## 2. Window 1: swap packaging, stay on 26.3.3

`apps/oci-staging/keycloak.yaml` tracks `HEAD` with auto-sync, prune and self-heal, so a merge deploys immediately. `root-app` reverts manual changes to that Application, so pause auto-sync **through Git**.

1. Before the window, merge a commit that removes `syncPolicy.automated` from `apps/oci-staging/keycloak.yaml`. Confirm the live Application shows it.
2. Announce. Scale Keycloak to 0.
3. Take a Data Pump export of `KEYCLOAK`.
4. Merge the Phase 1 branch and sync `keycloak` manually.
5. Keep migration strategy `validate`: it stops startup if the new image would alter the schema.
6. Run the checks below.

Rollback: revert the Phase 1 merge and sync. Restore `automated` once stable. Let it run a few days before window 2.

## 3. Window 2: upgrade to 26.8.4

Prepare beforehand:
- Create ATP user `KEYCLOAK_V2`.
- Add `DB_USER_V2` and `DB_PASSWORD_V2` to the Vault secret `keycloak`. Keep the old keys.
- On a branch: new image digest, `external-secret-postgres.yaml` reading the V2 keys, `KC_DB_SCHEMA=KEYCLOAK_V2`, migration strategy `update`.

In the window:

1. With auto-sync paused (as in window 1), scale Keycloak to 0. From here nothing writes to `KEYCLOAK`.
2. Export `KEYCLOAK` and import with `remap_schema=KEYCLOAK:KEYCLOAK_V2`. Use a new dump file name. Compare row counts.
3. Copy the dump out of the database to Object Storage.
4. Merge and sync. Wait until the pod is Ready. Do not restart it during the migration.
5. Run the checks. Decide go or rollback **before** announcing the service is back.

Rollback: revert the commit and sync. 26.3.3 starts against the untouched `KEYCLOAK` schema. Changes made on 26.8.4 (users, passwords, clients) are lost, so decide early.

Afterwards: set the strategy back to `validate`, restore `automated`, and drop `KEYCLOAK` after an agreed retention period (suggested: two weeks).

## Checks for both windows

- [ ] Discovery document shows issuer `https://keycloak.adaas-il.com/realms/master`
- [ ] Argo CD SSO: browser and `argocd login --sso`
- [ ] Grafana SSO with correct role mapping
- [ ] Platform app: login, API call with bearer token, logout and post-logout redirect
- [ ] `groups` claim present in tokens
- [ ] Admin console works; metrics scraped and dashboard populated

## Behaviour changes to test in window 2

| Change | Effect to look for |
|---|---|
| Wildcards in redirect URI hostnames no longer honoured (26.6.3) | "Invalid redirect_uri" on login |
| Post-logout redirect URIs always validated (26.8.4) | Logout fails |
| Loopback exceptions apply to literal IPs only (26.8.4) | `argocd login --sso` uses `localhost` |
| Scope assignment and admin permission rules tightened (26.6 to 26.8) | Admin automation gets 403 |
| Login theme redesign (26.7, 26.8) | Custom branding, if any |

## Follow-ups

- Other Bitnami dependencies remain: Redis (`platform-app`), the MySQL subchart (`flask-app`) and `bitnamilegacy/kubectl` in the pre-sync job. `bitnamilegacy` images get no security updates.
- Update the docs and scripts that use `/opt/bitnami` paths, and remove the destructive Keycloak reset scripts.
- Apply the same change to `oci-prod` only after it has its own hostname, database and Vault secret.
- Subscribe to Keycloak releases and patch on a schedule.

## References

- [Upgrading guide](https://www.keycloak.org/docs/latest/upgrading/index.html)
- [Database configuration](https://www.keycloak.org/server/db)
- [Supported configurations](https://www.keycloak.org/server/supported-configurations)
