**English** | [简体中文](Runtime-Status-Errors-and-Limits-Reference-zh-CN)

> Applies to DecisioWorks v1.4.0. Runtime license information remains authoritative.

# Runtime status, error codes, and resource limits

| Status | Meaning | Next step |
|---|---|---|
| `ok` | Action completed | Review output and evidence |
| `skipped` | Optional condition not configured | Confirm whether the step is required |
| `failed` | Controlled action failure | Diagnose by action, code, and diagnostic ID |
| Waiting | Stage not submitted | Complete prerequisites |
| No feasible solution | No solution found under current data, rules, and time | Review data and constraints; process-crash diagnostics use a separate status |
| Time limit reached | Solving ended at its limit | Check whether a feasible incumbent exists |

| Public error code | Meaning | Recommended action |
|---|---|---|
| `RUNTIME_LICENSE_MISSING` | No valid commercial license found | Check `license.rkey` location and permissions |
| `RUNTIME_LICENSE_EXPIRED` | License expired | Request and install a renewed license |
| `RUNTIME_LICENSE_HARDWARE_MISMATCH` | License does not match this device | Generate a request on the target device |
| `RUNTIME_PACKAGE_MISMATCH` | Package and authorization do not match | Verify release/license pairing |
| `RUNTIME_SIGNATURE_INVALID` | Signature validation failed | Use the original issuer file without repacking |
| `RUNTIME_UNAUTHORIZED` | Requested scope is not authorized | Check license level and scope |
| `RUNTIME_IMPORT_FAILED` | Controlled runtime failed to load | Check package, platform, Python, and dependencies |
| `RUNTIME_RESPONSE_INVALID` | Runtime returned an unrecognized result | Retain the diagnostic ID and contact support |
| `RUNTIME_EXECUTION_FAILED` | Execution did not complete normally | Review authorization and scenario configuration |

| Edition/level | Maximum solve time | Maximum threads |
|---|---:|---:|
| Research | 300 seconds | 10 |
| Commercial Basic | 1,800 seconds | 8 |
| Commercial Professional | 1,800 seconds | 8 |
| Commercial Enterprise | 7,200 seconds | 32 |
| Commercial Platform | Per platform authorization | Per platform authorization |

The Web cockpit should derive control ranges from runtime policy. Recipe values are requests and cannot exceed the active authorization. Public responses should contain a stable code, user guidance, and diagnostic ID, not a stack trace, absolute path, or license internals.
