# 🏢 Organization Duties

Back to [Home](Home) • Previous: [Your 8 Data Subject Rights](Your-8-Data-Subject-Rights)

This is the **behind-the-scenes** section: what companies must actually *do* to stay compliant.

## 1. Know your role: Controller vs. Processor

The law distinguishes **who decides** vs. **who just handles** the data.

```mermaid
graph LR
    C["🎯 Data CONTROLLER<br/>Decides WHY & HOW data is processed<br/>e.g. your bank or employer"]
    Pr["🔧 Data PROCESSOR<br/>Handles data on behalf of the controller<br/>e.g. cloud storage / email service"]
    C -->|"instructs"| Pr

    style C fill:#1f6feb,color:#fff,stroke:#0d419d
    style Pr fill:#fff8c5,stroke:#d4a72c
```

| Role | Who? | Example |
|------|------|---------|
| **Data Controller** | Decides *why* and *how* data is processed | Your **bank** or **employer** |
| **Data Processor** | Processes data *on behalf* of the controller | A **cloud storage** or **email** provider |

## 2. You need a lawful basis before you touch data

A company **cannot** process your data without one of **6 valid legal bases**:

```mermaid
graph TD
    Q{"Do you have a<br/>lawful basis?"}
    Q -->|"❌ No"| H["🛑 STOP<br/>Do not process the data"]
    Q -->|"✅ Yes"| G["You may process"]
    G --> B1["Consent"]
    G --> B2["Contract"]
    G --> B3["Legal Obligation"]
    G --> B4["Vital Interests"]
    G --> B5["Public Task"]
    G --> B6["Legitimate Interests"]

    style H fill:#ffebe9,stroke:#cf222e
    style G fill:#dafbe1,stroke:#2da44e
```

| Lawful basis | Meaning |
|--------------|---------|
| **Consent** | You gave **clear permission** |
| **Contract** | Needed to fulfill an **agreement** with you |
| **Legal Obligation** | The company must comply with a **law** (e.g. tax reporting) |
| **Vital Interests** | To **save someone's life** |
| **Public Task** | Performing a task in the **public interest** |
| **Legitimate Interests** | Flexible basis, used when the company's needs **don't override** your fundamental rights |

## 3. Security & breach notifications

- Use **"appropriate technical & organizational measures"** to secure data — e.g. **encryption** or **two-factor authentication**.
- If a **data breach** risks people's rights, notify the **authorities within 72 hours**.

```mermaid
graph LR
    A["🚨 Data breach detected"] --> B["⚖️ Assess risk to people's rights"]
    B -->|"risk present"| C["📢 Notify authorities<br/>within 72 hours"]
    C --> D["🧑 Inform the people affected<br/>if high risk"]

    style A fill:#ffebe9,stroke:#cf222e
    style C fill:#fff8c5,stroke:#d4a72c
```

## 4. Demonstrate accountability

To **prove** compliance, organizations often must:

```mermaid
graph LR
    A["📋 Demonstrate Compliance"] --> A1["Maintain Records<br/>what data & where it's stored"]
    A --> A2["Perform DPIAs<br/>for high-risk projects"]
    A --> A3["Appoint a DPO<br/>for large-scale / public bodies"]

    style A fill:#1f6feb,color:#fff,stroke:#0d419d
```

| Duty | What it means |
|------|---------------|
| **Maintain Records** | Detailed documentation of what data you collect and where it's stored |
| **Perform DPIAs** | A "**Data Protection Impact Assessment**" for high-risk projects to identify & minimize privacy risks |
| **Appoint a DPO** | Large-scale data handlers & public authorities designate a **Data Protection Officer** |

## ✅ One-glance summary

1. **Roles** → Controller (decides) vs. Processor (handles)
2. **Lawful basis** → pick 1 of 6 before processing
3. **Security** → protect data; report breaches in **72h**
4. **Accountability** → records, DPIAs, DPO

---
That completes the **three-part overview** of GDPR: ✅ core principles • ✅ your rights • ✅ company duties.

🏠 Back to [Home](Home)
