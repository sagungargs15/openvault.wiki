Welcome to the openvault wiki!

High Level Components
1. Workflow/Policy Engine
2. Tagging System
3. Accounting System
4. Multi-player Live collaboration Engine
5. Bitcoin Node
6. Custody Setup
7. RBAC-Admin Panel
8. Metadata Storage: DB (Auditable)

Details of High Level Components
1. Workflow/Policy Engine [Maker & Checker Process]
     * Rust based **Policy Engines**
         1. https://github.com/awslabs/aws-sdk-rust
         2. AWS IAM inspired policy engine in Rust - https://github.com/aajtodd/riam
         3. https://github.com/GopherJ/json-rules-engine-rs
     * Rust based **Workflow Engines** 
         1. Open-source Business Rules Engine - https://github.com/gorules/zen
         2. `acts` is a fast, tiny, extensiable workflow engine - https://github.com/yaojianpin/acts
         3. Implements novel, standalone tools/utilities - https://github.com/microsoft/openvmm/tree/main/xtask
         4. Floowey based local pipelines - orchestrates invoking a sequence of tools/utilities, without doing any non-trivial data processing itself - https://github.com/microsoft/openvmm/tree/main/flowey
     * Rust based **RBAC** 
         1. RBAC APIs for SAAS based services in Rust - https://github.com/bhatti/saas_rbac
         2. http server with RBAC permissions(axum/rbatis orm/vuejs) - https://github.com/rbatis/abs_admin
         3. An authorization library that supports access control models like ACL, RBAC, ABAC in Rust. - https://github.com/casbin/casbin-rs
2. RBAC-Admin Panel
3. Collaborative PSBTs Signer(Over a Hostile Network or a Trusted Network)
4. Headless Vault APIs (Military Grade)
5. Metadata Storage: Encrypted + Auditable (Immutable) + Backup File
6. Packaging & Bundling: Self Hosted on UniClient e.g. Desktop App or Headless Server
7. Enterprise Features. 
         1. Policy


