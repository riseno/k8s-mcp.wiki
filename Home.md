# k8s-mcp documentation

Safe, read-only-by-default MCP server for troubleshooting any Kubernetes cluster. Start with the [README](https://github.com/riseno/k8s-mcp/blob/main/README.md).

- [Install](install)
- [In-cluster endpoint (Helm)](in-cluster)
- [MCP clients](clients)
- [Tools](tools)
- [Output format](output)
- [Detection rules](rules)
- [Security and threat model](security)
- [Evals](evals)
- [FAQ](faq)
- [Progress](progress)
- [Architecture decisions](0001-crypto-provider)
  - [0002 Server in the bin crate](0002-merge-server-into-bin-crate)
  - [0003 YAML and time crates](0003-yaml-and-time-crates)
  - [0004 Deferred cache and provider crates](0004-defer-list-cache-and-provider-crates)
  - [0005 kind matrix and dist profile](0005-kind-matrix-and-dist-profile)
  - [0006 Provider enum dispatch](0006-provider-enum-dispatch)
  - [0007 AWS SDK on ring](0007-aws-sdk-on-ring)
  - [0008 find_problems: Services and PVCs in v0.2](0008-find-problems-services-pvcs-in-v0.2)
  - [0009 Mask Secret values in logs](0009-scrub-secret-values-from-logs)
  - [0010 Provider detection in core](0010-provider-detection-in-core)
