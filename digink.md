```mermaid
flowchart LR
    %% ===========================
    %% Internet Edge
    %% ===========================
    Internet((Internet))
    WAF["External WAF
         digink-uae-pub1.digink.io
         83.111.47.206"]
    EXTLB["Nginx Ingress Load Balancer
           10.97.58.79"]

    Internet --> WAF --> EXTLB

    %% ===========================
    %% Kubernetes Cluster
    %% ===========================
    subgraph K8sCluster["Kubernetes Cluster"]
        Ingress[Ingress Controller]

        EXTLB --> Ingress

        %% ===========================
        %% digink Namespace
        %% ===========================
        subgraph DIGINK["Namespace: digink"]
            StoreAPI["store-api
                      pod: digink-store-api-diginkuae"]
            StoreWEB["store-webapp
                      pod: digink-store-webapp-diginkuae"]
        end

        %% ===========================
        %% ihc Namespace
        %% ===========================
        subgraph IHC["Namespace: ihc"]
            SignWEB["signatures-webapp
                     pod: ihc-signatures-webapp-diginkuae"]
        end

        %% Ingress Routing
        Ingress -->|repox-api.digink.io| StoreAPI
        Ingress -->|repox.digink.io| StoreWEB
        Ingress -->|digink.io| SignWEB

        %% ===========================
        %% Observability Stack
        %% ===========================
        subgraph Observability["Observability"]
            FluentBit["Fluent Bit
                       daemonset: fluent-bit"]
            Prom["Prometheus node Exporter
                  prometheus kube state metrics
                  metrics server"]
            otelcollector["Open Telemetry collector
                           pod: otel-collector-opentelemetry-collector"]
        end

        StoreAPI --> FluentBit
        StoreAPI --> Prom
        StoreWEB --> FluentBit
        SignWEB --> FluentBit
    end

    %% ===========================
    %% External Services
    %% ===========================
    subgraph ExternalServices["External Data & Messaging"]
        S3["S3 Storage
            https://s3.dcvaults.com:9021/"]
        PG["PostgreSQL
            DB_CATALOG digink_store_api_diginkuae
            DB_HOST 10.105.2.112
            DB_NAME digink_store_api_diginkuae"]
        OS["OpenSearch
            OPENSEARCH_HOST 10.105.2.4"]
        BOTAI_URL["BOTAI_URL
                   https://api.evolvable.ai/"]
        DIGINK_CORE_API_URL["DIGINK_CORE_API_URL
                             https://core.ox.one/"]
        DIGINK_OAUTH2_URL["DIGINK_OAUTH2_URL
                           https://clients.ox.one"]
    end

    StoreAPI --> PG
    StoreAPI --> S3
    StoreAPI --> OS
    StoreAPI --> BOTAI_URL
    StoreAPI --> DIGINK_CORE_API_URL
    StoreAPI --> DIGINK_OAUTH2_URL
    

    StoreWEB --> StoreAPI
    SignWEB --> StoreAPI
