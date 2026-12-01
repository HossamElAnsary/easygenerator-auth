# The local single-node replica set (Architecture A08, A12). MongoDB 8.0 refuses
# to start on Linux kernels 6.19 through 7.0.13 (SERVER-121912); 7.0 does not.
FROM mongo:7.0.48@sha256:41e8195b2791692695e1dc9bd21cd51d0a3af05fff8ace9304a5c1acf94f1ae1

# Copied rather than bind-mounted, so starting Compose from another checkout
# never recreates the shared container with that checkout's files.
COPY scripts/mongo-init.js docker/mongodb/wait-and-init.js /opt/easy-generator/

CMD ["mongod", "--replSet", "easy-generator-rs", "--bind_ip_all", "--port", "27018"]
