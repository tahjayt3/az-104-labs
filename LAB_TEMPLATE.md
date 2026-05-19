# Lab [##] — [Lab Title]

> **Domain:** [AZ-104 Domain Name]  
> **Date Completed:** YYYY-MM-DD  
> **Duration:** ~X hours  
> **Difficulty:** Beginner / Intermediate / Advanced  
> **Status:** ✅ Complete / 🔄 In Progress

---

## 🎯 Objectives

- [ ] Objective 1
- [ ] Objective 2
- [ ] Objective 3

---

## 🧰 Prerequisites

- Azure free account or subscription
- Azure CLI installed (`az --version`)
- Resource group already created (or create in this lab)

---

## 🏗️ Architecture Overview

> Paste a diagram or screenshot here showing what you built.
> Tools: draw.io, Azure Architecture Icons, or a screenshot from the portal.

```
[Add diagram or screenshot]
```

---

## 📋 Steps

### Step 1 — [Step Title]

**What I did:**
Brief description of what this step accomplishes.

**Portal steps:**
1. Navigate to [Service] in Azure Portal
2. Click [Button/Option]
3. Configure [Setting] as follows:

**CLI equivalent:**
```bash
az [command] \
  --resource-group myRG \
  --name myResource \
  --location eastus
```

**Screenshot:**
> `assets/step1-[description].png`

---

### Step 2 — [Step Title]

**What I did:**
Brief description.

**CLI/PowerShell:**
```bash
# Azure CLI
az [command]

# PowerShell equivalent
Set-Az[Command]
```

**Screenshot:**
> `assets/step2-[description].png`

---

### Step 3 — [Step Title]

**What I did:**
Brief description.

**Config/Template used:**
```json
{
  "parameter": "value"
}
```

---

## ✅ Validation

How I confirmed everything worked:

```bash
# Example verification command
az [resource] show --name myResource --resource-group myRG
```

Expected output / screenshot of successful deployment:
> `assets/validation-[description].png`

---

## 🧠 Key Takeaways

- **Concept 1:** What I learned or found interesting
- **Concept 2:** Something that tripped me up and how I fixed it
- **Concept 3:** How this maps to the AZ-104 exam objective

---

## ⚠️ Gotchas / Troubleshooting

| Issue | Cause | Fix |
|-------|-------|-----|
| [Error or problem] | [Root cause] | [How you fixed it] |

---

## 💡 Real-World Application

> How would this be used in an actual job/environment?  
> Example: "At my current job, we'd use NSGs like this to segment traffic between..."

---

## 🔗 References

- [Microsoft Learn Module](https://learn.microsoft.com/)
- [Azure Docs — Resource Name](https://docs.microsoft.com/azure/)
- [John Savill video on this topic](https://youtube.com/)

---

## 🧹 Cleanup

```bash
# Always clean up to avoid charges
az group delete --name myRG --yes --no-wait
```

