# Zone-Based Control Testing Guide

## Table of Contents

- [[What is Zone-Based Control?](https://github.com/cloud-barista/cb-spider/wiki/Zone%E2%80%90based-Control)](https://github.com/cloud-barista/cb-spider/wiki/Zone%E2%80%90based-Control)
- [[Environment Setup](https://chatgpt.com/c/67847413-12a4-800f-b5d5-83010fc4a2d9#environment-setup)](#environment-setup)
- [[Test Cases](https://chatgpt.com/c/67847413-12a4-800f-b5d5-83010fc4a2d9#test-cases)](#test-cases)
  - [[Case 1: Check Resource Zone Information](https://chatgpt.com/c/67847413-12a4-800f-b5d5-83010fc4a2d9#case-1-check-resource-zone-information)](# case-1-check-resource-zone-information)
  - [[Case 2: Default Zone Test](https://chatgpt.com/c/67847413-12a4-800f-b5d5-83010fc4a2d9#case-2-default-zone-test)](#case-2-default-zone-test)
  - [[Case 3: Target Zone Test](https://chatgpt.com/c/67847413-12a4-800f-b5d5-83010fc4a2d9#case-3-target-zone-test)](#case-3-target-zone-test)
  - [[Case 4: Verify Zone Mismatch Error Message](https://chatgpt.com/c/67847413-12a4-800f-b5d5-83010fc4a2d9#case-4-verify-zone-mismatch-error-message)](#case-4-verify-zone-mismatch-error-message)

---

## Environment Setup

```plaintext
- CB-SPIDER: 0.10.1
- CSP: AWS
- Region: us-east-2
- Default Zone: us-east-2a
- Target Zone: us-east-2b
- VM Spec: t2.micro
- VM Image: ami-00afc76f2b7273d3b
- Disk: Size - 1GB / Type - gp2
```

---

## Test Cases

### Case 1: Check Resource Zone Information

#### Objective:

Verify the zone information of the provisioned resources.

#### Steps:

1. List all resources created in the default and target zones.
2. Ensure the zone information matches the expected configuration.

#### Expected Result:

- Resource details include accurate zone information.

---

### Case 2: Default Zone Test

#### Objective:

Test resource provisioning in the default zone (`us-east-2a`).

#### Steps:

1. Configure the default zone in the environment settings.
2. Provision a VM in the default zone.
3. Verify that the VM is running in the default zone.

#### Expected Result:

- VM is successfully created in the `us-east-2a` zone.

---

### Case 3: Target Zone Test

#### Objective:

Test resource provisioning in the target zone (`us-east-2b`).

#### Steps:

1. Update the configuration to specify the target zone.
2. Provision a VM in the target zone.
3. Confirm the VM is running in the `us-east-2b` zone.

#### Expected Result:

- VM is successfully created in the `us-east-2b` zone.

---

### Case 4: Verify Zone Mismatch Error Message

#### Objective:

Validate error handling when there is a zone mismatch.

#### Steps:

1. Attempt to access or manage a resource in an incorrect zone.
2. Observe the error message returned by the system.

#### Expected Result:

- System displays a clear and descriptive error message indicating the zone mismatch.

---

By following this guide, you can effectively test the Zone-Based Control feature in CB-SPIDER and ensure it operates as expected under various scenarios.