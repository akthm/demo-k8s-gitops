# Official Keycloak plus the Oracle JDBC driver and wallet libraries, pre-built
# for `start --optimized`. Build one image per Keycloak version (see versions/).
ARG KC_VERSION

FROM quay.io/keycloak/keycloak:${KC_VERSION} AS builder
ARG ORACLE_VERSION
ARG OJDBC_SHA256
ARG ORAI18N_SHA256
ARG ORACLEPKI_SHA256
ENV KC_DB=oracle
ENV KC_HEALTH_ENABLED=true
ENV KC_METRICS_ENABLED=true
ENV KC_FEATURES=token-exchange,admin-fine-grained-authz
ADD --chown=keycloak:keycloak --chmod=644 --checksum=sha256:${OJDBC_SHA256} \
  https://repo1.maven.org/maven2/com/oracle/database/jdbc/ojdbc17/${ORACLE_VERSION}/ojdbc17-${ORACLE_VERSION}.jar /opt/keycloak/providers/ojdbc17.jar
ADD --chown=keycloak:keycloak --chmod=644 --checksum=sha256:${ORAI18N_SHA256} \
  https://repo1.maven.org/maven2/com/oracle/database/nls/orai18n/${ORACLE_VERSION}/orai18n-${ORACLE_VERSION}.jar /opt/keycloak/providers/orai18n.jar
ADD --chown=keycloak:keycloak --chmod=644 --checksum=sha256:${ORACLEPKI_SHA256} \
  https://repo1.maven.org/maven2/com/oracle/database/security/oraclepki/${ORACLE_VERSION}/oraclepki-${ORACLE_VERSION}.jar /opt/keycloak/providers/oraclepki.jar
RUN /opt/keycloak/bin/kc.sh build

FROM quay.io/keycloak/keycloak:${KC_VERSION}
COPY --from=builder /opt/keycloak/ /opt/keycloak/
ENTRYPOINT ["/opt/keycloak/bin/kc.sh"]
