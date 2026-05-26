# ─────────────────────────────────────────────────
# Dockerfile — testApp / Foldy 공통 (Spring Boot 3.5 / JDK 17)
#
# 위치:
#   team3-testApp/testApp/Dockerfile
#   team3-app/Foldy/Dockerfile   (Foldy 적용 시 그대로 복사)
# ─────────────────────────────────────────────────

# Stage 1: Build
FROM eclipse-temurin:17-jdk-jammy AS builder
WORKDIR /app

# 의존성 캐싱 레이어 (pom.xml 먼저 → 소스만 바뀌면 재다운로드 스킵)
COPY pom.xml mvnw ./
COPY .mvn .mvn
RUN chmod +x mvnw && ./mvnw dependency:go-offline -q

COPY src src
RUN ./mvnw clean package -DskipTests -q

# ─────────────────────────────────────────────────
# Stage 2: Runtime (JRE만 → 이미지 경량화)
FROM eclipse-temurin:17-jre-jammy

RUN apt-get update && \
    apt-get install -y --no-install-recommends curl && \
    rm -rf /var/lib/apt/lists/* && \
    groupadd --system foldy && \
    useradd  --system --gid foldy foldy

WORKDIR /app

COPY --from=builder /app/target/*.jar app.jar
RUN chown foldy:foldy app.jar

USER foldy

EXPOSE 8080

# k8s probe 대상 — actuator 필요 (pom.xml에 spring-boot-starter-actuator 포함 확인)
HEALTHCHECK --interval=30s --timeout=5s --start-period=40s --retries=3 \
  CMD curl -f http://localhost:8080/actuator/health || exit 1

ENTRYPOINT ["java", "-jar", "app.jar"]
