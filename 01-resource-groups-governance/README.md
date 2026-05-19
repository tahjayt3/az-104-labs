# Lab 01 — Resource Groups, Locks & Tags

> **Domain:** Identity, Governance & Compliance  
> **Date Completed:** 2025-01-01  
> **Duration:** ~1 hour  
> **Difficulty:** Beginner  
> **Status:** ✅ Complete

---

## 🎯 Objectives

- [x] Create a Resource Group in multiple regions
- [x] Apply Tags to resources for cost tracking
- [x] Configure a Resource Lock (ReadOnly / Delete)
- [x] Assign a built-in Azure Policy

---

## 🏗️ Architecture Overview

```
Subscription
└── Resource Group: rg-lab01-eastus
    ├── Tags: env=lab, owner=tahj, project=az104
    ├── Lock: Delete lock applied
    └── Policy: "Allowed locations" assigned
```

---

## 📋 Steps

### Step 1 — Create a Resource Group

```bash
az group create \
  --name rg-lab01-eastus \
  --location eastus \
  --tags env=lab owner=tahj project=az104
```

### Step 2 — Apply a Resource Lock

```bash
az lock create \
  --name lock-lab01-nodelete \
  --resource-group rg-lab01-eastus \
  --lock-type CanNotDelete \
  --notes "AZ-104 lab protection"
```

### Step 3 — Assign a Policy

```bash
az policy assignment create \
  --name "allow-eastus-only" \
  --scope /subscriptions/{sub-id}/resourceGroups/rg-lab01-eastus \
  --policy "e56962a6-4747-49cd-b67b-bf8b01975c4f" \
  --params '{"listOfAllowedLocations": {"value": ["eastus"]}}'
```

---

## ✅ Validation

```bash
az group show --name rg-lab01-eastus
az lock list --resource-group rg-lab01-eastus
```

---

## 🧠 Key Takeaways

- Tags are metadata only — they power cost management but don't enforce anything
- Locks override RBAC — even an Owner can't delete without removing the lock first
- Policies have ~30 min eval delay after assignment

---

## ⚠️ Gotchas

| Issue | Cause | Fix |
|-------|-------|-----|
| Policy didn't apply immediately | ~30 min eval cycle | Wait or trigger manual scan |
| Lock blocked my own delete | CanNotDelete blocks everyone | Remove lock first |

---

## 💡 Real-World Application

At a law firm, you'd use RG structure to separate dev/test/prod. Tags feed into Cost Management so cloud spend can be charged back to specific departments or clients.

---

## 🧹 Cleanup

```bash
az lock delete --name lock-lab01-nodelete --resource-group rg-lab01-eastus
az group delete --name rg-lab01-eastus --yes --no-wait
```
