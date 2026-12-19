# Cloud and Infrastructure Security for AI

> **In one sentence:** most AI breaches use ordinary holes such as open servers, leaked keys and too much permission, so fix those first.

## The words

| Term | Plain meaning |
|---|---|
| **GPU** | The chip that runs AI models. Expensive, so thieves want it |
| **Container** | A packed program that shares the host's core system |
| **Kubernetes** | Software that runs many containers on many machines |
| **IAM** | Identity and access management: who may do what in the cloud |
| **Secret** | A password, key or token |
| **Inference server** | The program that answers questions using a model |
| **Egress** | Traffic going **out** of your network |
| **IaC** | Infrastructure as code: your cloud setup written in files |

## A sensible layout

```mermaid
flowchart LR
    U[Users] --> G[API gateway<br/>login, limits]
    subgraph Private network
      G --> A[App]
      A --> PG[Policy check]
      PG --> I[Inference server]
      PG --> V[(Vector database)]
      PG --> S[Sandbox for code]
      K[Secrets manager] --> A
      A --> L[Logs]
    end
    S --> E[Egress proxy<br/>allowlist only]
    E --> N[Internet]
```

Three things to notice: only the gateway is public, the sandbox cannot see secrets, and everything leaving goes through one door.

## Known mistakes

| Mistake | Real case |
|---|---|
| AI server open to the internet | [ShadowRay](https://www.cve.org/CVERecord?id=CVE-2023-48022): attackers used exposed Ray servers. Ray's makers say it is only meant for a controlled network |
| Old inference tool | [CVE-2024-37032](https://www.cve.org/CVERecord?id=CVE-2024-37032) in Ollama before 0.1.34 |
| Builder tool with no login | [CVE-2025-3248](https://www.cve.org/CVERecord?id=CVE-2025-3248) in Langflow before 1.3.0, score 9.8 |
| Stolen cloud keys used to run models | "LLM jacking", ATLAS CS0030 |
| Data pipeline that runs code from a dataset | Hugging Face, July 2026 |

## Isolation: how strong a box do you need?

| Level | Example | Use when |
|---|---|---|
| Process | Plain program | Your own trusted code |
| Container | Docker | Trusted code, many apps |
| Container with its own kernel layer | [gVisor](https://github.com/google/gvisor) | Code written by an AI |
| Small virtual machine | [Firecracker](https://github.com/firecracker-microvm/firecracker), [Kata](https://github.com/kata-containers/kata-containers) | Code from strangers, many customers |
| Hardware-protected | Confidential computing | You do not want to trust the cloud operator |

A normal container is **not** a strong wall, because everything shares one kernel (the core of the operating system).

## Sandbox rules for agents

NVIDIA's AI red team lists these as mandatory for coding agents:

1. Block network access to unknown places.
2. Block writing files outside the workspace.
3. Block writing to the agent's own settings and extension files.

They also recommend separating the kernel with virtualization, hiding secrets, asking fresh approval for every exception, and throwing the sandbox away often.

Rule 3 surprises people. If an agent can edit its own rules, one injection can become permanent.

## Kubernetes starter settings

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: agent-sandbox
spec:
  runtimeClassName: gvisor            # needs gVisor installed on the node
  automountServiceAccountToken: false # no cluster key inside
  containers:
    - name: runner
      image: registry.example.com/runner@sha256:REPLACE_WITH_REAL_DIGEST
      securityContext:
        runAsNonRoot: true
        allowPrivilegeEscalation: false
        readOnlyRootFilesystem: true
        capabilities: { drop: ["ALL"] }
      resources:
        limits: { cpu: "1", memory: 1Gi }
---
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: agent-no-egress
spec:
  podSelector: {}
  policyTypes: [Egress]   # nothing listed, so nothing may leave
```

The network rule only works if your cluster's network plugin supports NetworkPolicy. Test it: try to reach a website from inside.

## GPU notes

- GPU memory may keep old data. Do not share one GPU between customers without proper isolation.
- GPU drivers run with high rights, so patch them quickly.
- Watch for sudden use at night. It may be someone mining or running their own model.

## Confidential computing

Data is normally encrypted on disk and on the network, but open while in use. **Confidential computing** also protects it in memory, with a hardware proof called **attestation**. [Apple's Private Cloud Compute](https://security.apple.com/blog/private-cloud-compute/) is a well-explained real design. It protects against a curious operator. It does **not** stop prompt injection.

## Checklist

- [ ] No model server, notebook or vector database is open to the internet
- [ ] Every service has its own identity with few rights
- [ ] Keys are in a secrets manager and change regularly
- [ ] Agents run in a sandbox with an outbound allowlist
- [ ] Spending limits and alerts are on
- [ ] Container images are pinned by digest and scanned
- [ ] Backups have been restored at least once, as a test

## Sources

[NVIDIA sandbox guidance, January 2026](https://developer.nvidia.com/blog/practical-security-guidance-for-sandboxing-agentic-workflows-and-managing-execution-risk/) · [Kubernetes security](https://kubernetes.io/docs/concepts/security/) · [AWS AI Security Scoping Matrix](https://aws.amazon.com/ai/security/generative-ai-scoping-matrix/) · [Databricks AI Security Framework](https://www.databricks.com/resources/whitepaper/databricks-ai-security-framework-dasf)

---

<sub>⬅️ [AI Supply Chain Security](../09-ai-supply-chain/README.md) · 🏠 [Home](../README.md) · 📖 [Glossary](../24-glossary/README.md) · [AI Red Teaming](../11-ai-red-teaming/README.md) ➡️</sub>
