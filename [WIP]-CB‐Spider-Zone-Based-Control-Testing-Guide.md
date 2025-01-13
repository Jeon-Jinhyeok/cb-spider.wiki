# Zone-Based Control Testing Guide

## Table of Contents

- [What is Zone-Based Control?](https://github.com/cloud-barista/cb-spider/wiki/Zone%E2%80%90based-Control)
- [Environment Setup](https://chatgpt.com/c/67847413-12a4-800f-b5d5-83010fc4a2d9#environment-setup)
- [Test Cases](https://chatgpt.com/c/67847413-12a4-800f-b5d5-83010fc4a2d9#test-cases)
  - [Case 1: Check Resource Zone Information](https://chatgpt.com/c/67847413-12a4-800f-b5d5-83010fc4a2d9#case-1-check-resource-zone-information)
  - [Case 2: Default Zone Test](https://chatgpt.com/c/67847413-12a4-800f-b5d5-83010fc4a2d9#case-2-default-zone-test)
  - [Case 3: Target Zone Test](https://chatgpt.com/c/67847413-12a4-800f-b5d5-83010fc4a2d9#case-3-target-zone-test)
  - [Case 4: Verify Zone Mismatch Error Message](https://chatgpt.com/c/67847413-12a4-800f-b5d5-83010fc4a2d9#case-4-verify-zone-mismatch-error-message)

---

## Environment Setup

```plaintext
- CB-SPIDER: 0.10.1
- CSP: AWS
- Region: us-east-2
- Default Zone(Connection): us-east-2a (United States, Ohio)
- Target Zone: us-east-2b (United States, Ohio)
- VM Spec: t2.micro
- VM Image: ami-00afc76f2b7273d3b
- Disk: Size - 1GB / Type - gp2
```

---

## Test Cases

### Case 1: Check Resource Zone Information

#### Objective:

Verify the zone information of the provisioned resources(Subnet, Disk, VM).

#### Steps:

1. List all resources created in the default and target zones.
2. Ensure the zone information matches the expected configuration.

#### Expected Result:

- Resource details include accurate zone information.

#### Examples:

<p align="center">
  <img src="https://github.com/user-attachments/assets/9cc045bf-8393-4bad-93fc-28b87d2dce93" alt="VPC/Subnet Management" width="50%">
  <br>
  <em>Figure 1: VPC/Subnet Management</em>
</p>

<p align="center">
  <img src="https://github.com/user-attachments/assets/4db34c2d-ca75-44e3-819d-a9f443045233" alt="Disk Management" width="50%">
  <br>
  <em>Figure 2: Disk Management</em>
</p>

<p align="center">
  <img src="https://github.com/user-attachments/assets/92e1073c-92e3-4dd4-baf1-939a9370c732" alt="VM Provisioning Info" width="50%">
  <br>
  <em>Figure 3: VM Provisioning Info</em>
</p>

---

### Case 2: Default Zone Test

#### Objective:
Test resource provisioning in the default zone (`us-east-2a`).

#### Steps:
1. Create a subnet `s1` in the default zone (us-east-2a).
2. Create a disk `d1` in the default zone.
3. Provision a VM in the subnet `s1`.
4. Attach the disk `d1` to the VM.
5. Detach the disk `d1` from the VM.

#### Expected Result:
- Subnet `s1` and disk `d1` are successfully created in the default zone (`us-east-2a`).
- VM1 is successfully created in the `us-east-2a` zone.
- Disk `d1` is successfully attached to the `VM1`.
- Disk `d1` is successfully detached from the `VM1`.

#### Examples:
<table align="center">
  <tr>
    <td align="center">
      <img src="https://github.com/user-attachments/assets/787174c8-4a17-42a6-b7a5-e425afedc9dd" alt="Disk Attach to Default Zone" width="100%">
      <br>
      <em>Figure 4: Disk Attach to Default Zone</em>
    </td>
    <td align="center">
      <img src="https://github.com/user-attachments/assets/b1c02b13-72dc-4f72-ad63-83e34241a6dc" alt="Disk Detach from Default Zone" width="100%">
      <br>
      <em>Figure 5: Disk Detach from Default Zone</em>
    </td>
  </tr>
</table>

---

### Case 3: Target Zone Test

#### Objective:
Test resource provisioning in the target zone (`us-east-2b`).

#### Steps:
1. Create a subnet `s2` in the target zone (`us-east-2b`).
2. Create a disk `d2` in the target zone.
3. Provision a `VM2` in the subnet `s2`.
4. Attach the disk `d2` to the `VM2`.
5. Detach the disk `d2` from the `VM2`.

#### Expected Result:
- Subnet `s2` and disk `d2` are successfully created in the target zone (`us-east-2b`).
- `VM2` is successfully created in the `us-east-2b` zone.
- Disk `d2` is successfully attached to the `VM2`.
- Disk `d2` is successfully detached from the `VM2`

#### Examples:
<table align="center">
  <tr>
    <td align="center">
      <img src="https://github.com/user-attachments/assets/787174c8-4a17-42a6-b7a5-e425afedc9dd" alt="Disk Attach to Target Zone" width="100%">
      <br>
      <em>Figure 6: Disk Attach to Target Zone</em>
    </td>
    <td align="center">
      <img src="https://github.com/user-attachments/assets/b1c02b13-72dc-4f72-ad63-83e34241a6dc" alt="Disk Detach from Target Zone" width="100%">
      <br>
      <em>Figure 7: Disk Detach from Target Zone</em>
    </td>
  </tr>
</table>

---

### Case 4: Verify Zone Mismatch Error Message

#### Objective:
Validate error handling when there is a zone mismatch.

#### Steps:
1. Attempt to interaction with  a resource in an incorrect zone.
2. Attempt to attach `d1` (in `us-east-2a`) to `VM2` (in `us-east-2b`) using the API / CLI
3. Observe the error message returned by the system.

#### API Details:
- **Method**: `PUT`
- **Endpoint**: `http://localhost:1024/spider/disk/aws-ohio-disk-1/attach
- **Request Body**:
    ```json
    {
      "ConnectionName": "aws-config01",
      "ReqInfo": {
        "VMName": "aws-ohio-vm-2"
      }
    }
    ```

#### Expected Result:
- System Should return a **Zone Mismatch** Error response, clearly indicating that the disk and the VM are not in the same availability zone.

#### Example Response:
```json
{
  "message": "InvalidVolume.ZoneMismatch: The volume 'vol-0fb0eede632787658' is not in the same availability zone as instance 'i-08bdefda0ac12fef5'\nstatus code: 400, request id: 60e134ec-8477-4679-88a8-a70d057a62c8"
}
```

---

By following this guide, you can successfully test the Zone-Based Control feature in CB-SPIDER and ensure it operates as expected under various scenarios.