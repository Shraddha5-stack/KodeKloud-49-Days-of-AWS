# Day 32 – Snapshot and Restoration of an RDS Instance

## 📌 Overview

Today's task focused on creating a manual snapshot of an existing Amazon RDS instance and restoring a new RDS instance from that snapshot using the AWS CLI.

## 🎯 Task Requirements

- Create a manual snapshot of the existing RDS instance.
- Use the snapshot name `nautilus-snapshot`.
- Restore a new RDS instance named `nautilus-snapshot-restore`.
- Use the `db.t3.micro` instance class.
- Keep the restored instance Single-AZ.
- Verify that the restored instance reaches the `available` state.

## 🛠️ AWS Services Used

- Amazon RDS
- AWS CLI

## ⚙️ Configuration

| Setting | Value |
|---|---|
| AWS Region | us-east-1 |
| Source RDS Instance | nautilus-rds |
| Snapshot Name | nautilus-snapshot |
| Restored Instance | nautilus-snapshot-restore |
| Database Engine | MySQL 8.4.5 |
| Instance Class | db.t3.micro |
| Storage Type | gp2 |
| Allocated Storage | 5 GiB |
| Availability | Single-AZ |

## 🚀 Implementation Steps

1. Checked the status of the existing RDS instance `nautilus-rds`.
2. Created a manual snapshot named `nautilus-snapshot`.
3. Waited until the snapshot status became `available`.
4. Restored the snapshot into a new RDS instance named `nautilus-snapshot-restore`.
5. Verified the restored instance configuration.
6. Confirmed that the restored RDS instance reached the `available` state.

## ✅ Verification

The restored RDS instance was successfully verified.

- **DB Instance:** `nautilus-snapshot-restore`
- **Instance Class:** `db.t3.micro`
- **Status:** `available`
- **Multi-AZ:** `false`

## 📸 Screenshot

Task and solution are captured together in one screenshot:

`Pictures/Screenshots/Day-32-Task-and-Solution.png`

## 📚 Key Learnings

- Learned how to create manual RDS snapshots.
- Understood how to restore an RDS instance from a snapshot.
- Learned the importance of snapshots for database backup and recovery.
- Practiced verifying RDS instance status and configuration using AWS CLI.

## 🎉 Conclusion

Successfully completed Day 32 by creating a manual snapshot of an existing Amazon RDS instance and restoring a new instance from that snapshot. Verified that the restored database was available and configured as required.


