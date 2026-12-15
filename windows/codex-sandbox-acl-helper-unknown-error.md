# Windows Codex Sandbox: Diagnosing `helper_unknown_error` and ACL Provisioning Failures

## Summary

This case study documents a Windows Codex Desktop sandbox setup failure that surfaced as a generic `helper_unknown_error`. The useful diagnostic signal was in the sandbox helper logs: ACL operations against an administrator-owned project directory and its `.git` directory failed with Windows error 5 (Access Denied) while attempting to obtain the access needed to update the DACL.

A narrowly scoped ACL correction was followed by successful project write-root provisioning. This is a field report from one environment, not a universal Codex fix.

## Symptoms

The initial diagnostic state included:

- `codex doctor --json` reported a sandbox helper failure.
- The selected sandbox backend was `elevated`.
- The helper reported provisioning errors.
- Historical helper logs showed ACL checks or grants failing with `os error 5`.
- The affected targets were the project root and its `.git` directory.

The generic `helper_unknown_error` was not sufficiently specific to identify the cause by itself.

## Root cause

The project directory and its `.git` directory were owned by the local Administrators group. The interactive user had ordinary project access but did not have the specific DACL rights the helper needed to manage sandbox ACL entries.

The relevant Windows rights were:

- `READ_CONTROL` (`0x00020000`)
- `WRITE_DAC` (`0x00040000`)

Combined mask:

- `0x00060000`

The helper's attempt to open the affected security descriptors for ACL management failed with Access Denied. An isolated user-owned test directory provisioned successfully, which helped distinguish a project ACL/ownership issue from a general inability to run the helper.

## Investigation

The investigation used these checks:

1. Inspect the most recent Codex sandbox helper log, not just the high-level doctor summary.
2. Identify the exact paths and ACL operations associated with the failure.
3. Inspect owner, inheritance state, and explicit/inherited ACEs for the project root and `.git` separately.
4. Compare behavior with an isolated directory owned by the interactive user.
5. Back up the target security descriptors before making any ACL change.
6. Verify the actual ACE mask after the change; do not assume a high-level ACL API preserved an exact mask.

### Important API detail

In this environment, constructing a .NET `FileSystemAccessRule` unexpectedly included the `SYNCHRONIZE` right in addition to the requested rights. The intended mask `0x60000` became `0x160000`.

For an exact ACE mask, a low-level `CommonAce` construction was tested in memory, including serialization/deserialization round-trip verification. The live correction then used an exact Allow ACE with mask `0x60000`.

This behavior may depend on the API and environment. Always inspect the resulting raw ACE mask rather than assuming the requested mask was applied exactly.

## Resolution

After a security-descriptor backup and explicit approval, the affected targets were corrected with a narrowly scoped explicit Allow ACE for the interactive user's SID:

- Type: Allow
- Mask: `0x00060000` (`READ_CONTROL | WRITE_DAC`)
- Inheritance: none on the added ACE
- No `SYNCHRONIZE`, Modify, Write, Delete, Write Owner, or Full Control rights were added by this ACE.

The existing owner, group, inheritance configuration, DACL control flags, and unrelated ACEs were preserved. The project root's unintended earlier `0x160000` ACE was replaced with the exact `0x60000` ACE; the matching minimal ACE was added to `.git`.

Do not copy a SID, path, or ACL command blindly from this case. Determine the correct interactive user SID and the current ACL on the machine being repaired. Back up the security descriptors and obtain authorization before changing them.

## Verification

Verification was performed in the actual project workspace after the ACL correction:

- The Codex doctor command returned exit code 0.
- `sandbox.helpers.status` was `ok`.
- Sandbox provisioning was reported as `complete`.
- Filesystem and network sandbox modes were reported as `restricted`.
- A harmless `Get-Location` command ran from the intended project directory.
- New helper log entries showed the project root receiving a write Allow ACE.
- New helper log entries showed an explicit Deny ACE protecting `.git`.
- Write-root processing reported `errors=[]`.
- The earlier project-root/`.git` `WRITE_DAC` / `os error 5` failure did not recur in the new log.

The log did not expose an explicit helper process exit code, so that specific value remained unverified.

## Limitations and remaining warnings

The helper continued to report a separate read-ACL warning for a profile subdirectory (named `Intel` in the original environment). That warning was not the same as the project write-root ACL failure and was not changed as part of this fix.

A separate `SetFileAttributesW` Access Denied warning against a default profile directory also appeared; it should not be conflated with the DACL-opening `os error 5` failure.

The result supports the conclusion that the project write-provisioning failure was resolved in this environment. It does **not** prove that every helper warning was eliminated or that the same cause applies to all Windows Codex sandbox failures.

## Practical checklist

When encountering `helper_unknown_error` or sandbox provisioning errors on Windows:

- [ ] Read the newest helper log and locate the first failing ACL operation.
- [ ] Distinguish `READ_CONTROL` / `WRITE_DAC` failures from unrelated profile read-ACL warnings.
- [ ] Inspect the project root and `.git` security descriptors separately.
- [ ] Check owner, inheritance, explicit ACEs, and the exact raw access mask.
- [ ] Test an isolated user-owned directory to determine whether the failure is project-specific.
- [ ] Back up security descriptors before any change.
- [ ] Grant only the minimum rights required; avoid broad Modify or Full Control grants.
- [ ] Verify the resulting ACE mask directly.
- [ ] Run `codex doctor`, then separately verify provisioning in the real project workspace.
- [ ] Confirm new helper log entries show successful write-root processing.

## Keywords

`Codex Desktop`, `Windows sandbox`, `helper_unknown_error`, `os error 5`, `Access Denied`, `READ_CONTROL`, `WRITE_DAC`, `DACL`, `CommonAce`, `FileSystemAccessRule`, `sandbox provisioning`
