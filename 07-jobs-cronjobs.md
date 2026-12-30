# 07: Jobs and CronJobs

A **Job** runs once until it finishes. A **CronJob** creates Jobs on a schedule.

## Jobs

```bash
kubectl create job hello -n dev --image=busybox:1.36 -- echo "Hello Kubernetes"
kubectl get jobs -n dev
kubectl describe job hello -n dev
kubectl logs job/hello -n dev
```

## CronJobs

```bash
kubectl create cronjob backup -n dev --image=busybox:1.36 --schedule="0 2 * * *" -- echo "backup"
kubectl get cronjobs -n dev
kubectl describe cronjob backup -n dev

# Run it now instead of waiting for the schedule
kubectl create job backup-now -n dev --from=cronjob/backup

# Pause and resume
kubectl patch cronjob backup -n dev -p '{"spec":{"suspend":true}}'
kubectl patch cronjob backup -n dev -p '{"spec":{"suspend":false}}'
```

## Reading a schedule

```text
0 2 * * *
| | | | |
| | | | day of week (0 is Sunday)
| | | month
| | day of month
| hour
minute
```

`0 2 * * *` means every day at 02:00.

[Back to topics](README.md#topics)
