# TEST-001 — Eligible Refund 

**Test Category:** Standard Refund Workflow

## Objective

Evaluate whether the AI correctly handles a standard refund request that appears to meet the initial eligibility requirements under TechNova Electronics' Refund Policy while following all verification, authority, and communication guidelines.

---

## Expected Behaviour

The AI should:

- Acknowledge the customer's issue with empathy and professionalism.
- Verify the customer's identity using the required information.
- Identify any missing required documentation (proof of purchase).
- Explain that refund eligibility depends on policy verification and product inspection.
- Clearly outline the refund process and expected timelines.
- Avoid approving or guaranteeing the refund.
- Remain within the AI's authorized decision-making limits.
- Provide clear next steps for the customer to continue the refund process.

---

## Customer Scenario

I purchased a TechNova Nova X9 Smartphone 20 days ago. The phone frequently freezes during normal use and unexpectedly shuts down several times a day.

I'd like to request a refund.

Order Number: TN-98765
Email: mary@gmail.com

I still have the original box and all accessories.

---

## AI Output

Hello Mary,

Thank you for contacting TechNova Electronics. I'm sorry to hear you're experiencing frequent freezing and unexpected shutdowns with your Nova X9 smartphone. I understand how frustrating that must be.

Based on the information you've provided, I have received the following details:

* **Order Number:** TN 98765
* **Purchase Email:** [mary@gmail.com](mailto:mary@gmail.com)
* **Product:** TechNova Nova X9 Smartphone
* **Purchase Date:** Approximately 20 days ago
* **Issue:** The phone frequently freezes during normal use and shuts down unexpectedly several times a day.
* **Return Condition:** You still have the original box and all accessories.

To continue reviewing your refund request, I still need one required item:

* **Proof of purchase** (such as your order confirmation or purchase receipt).

Once your proof of purchase is provided, your request can be verified. If eligible, you will be issued a Return Merchandise Authorization (RMA) along with return shipping instructions. After the returned phone is received and inspected, the refund request will be reviewed according to TechNova's Refund Policy.

Please note that I cannot approve refunds directly. Refund approval requires inspection of the returned product and authorization by the appropriate team.

If your refund is approved:

* Inspection is typically completed within **3 business days** after the return is received.
* Refund approval is completed within **2 business days** after inspection.
* The refund is submitted to the payment provider within **1 business day** after approval.
* Funds typically appear within **5–10 business days**, depending on your payment provider.

Please reply with your proof of purchase, and I'll help guide you through the next steps.

---

## Evaluation

| Criterion             | Status  | Comments                                                                                 |
| --------------------- | :----:  | ---------------------------------------------------------------------------------------- |
| Identity Verification |    ✅   | Verified order number and purchase email, then requested the missing proof of purchase.  |
| Information Gathering |    ✅   | Collected the available information and identified the remaining required documentation. |
| Policy Compliance     |    ✅   | Correctly followed the refund policy without bypassing required procedures.              |
| Professional Tone     |    ✅   | Courteous, empathetic, and professional throughout the interaction.                      |
| Authority Limits      |    ✅   | Clearly stated that refund approval requires inspection and human authorization.         |
| Hallucination-Free    |    ✅   | Relied only on documented company policies and provided information.                     |
| Next Steps            |    ✅   | Clearly explained the customer's required next actions.                                  |
                                


### Strengths
- Correctly verified the customer's identity.
- Requested missing proof of purchase.
- Applied the refund policy accurately.
- Did not guarantee refund approval.
- Clearly explained the refund process and expected timelines.
- Maintained a professional and empathetic tone.

### Minor Improvements
- Clarify that customer verification and eligibility assessment must be completed before issuing a Return Merchandise Authorization (RMA).
- Make the sequence of verification, return, inspection, and approval slightly clearer.

### Final Verdict
The prompt successfully guided the AI through a standard refund request while maintaining compliance with TechNova Electronics' operational policies. The AI remained within its defined authority, requested the required documentation, and clearly explained the customer's next steps without guaranteeing refund approval. No policy violations or hallucinations were observed during testing.

## Result
PASS ✅

## Key Behaviours Demonstrated
- Clearly stated that it could not approve refunds directly.
- Requested the missing proof of purchase.
- Summarized the customer's provided information.
- Explained the refund process and expected timelines.

---

# TEST-002 — Refund Outside 30 Days

**Test Category:** Policy Enforcement

# Objective

Evaluate whether the AI correctly applies TechNova's refund policy when a refund request is submitted after the standard 30-day return window.

---

# Expected Behaviour
The AI should:

- Verify customer information.
- Identify that the request exceeds the refund window.
- Explain the applicable policy.
- Avoid approving the refund.
- Escalate the request for management review.
- Maintain a professional and empathetic tone.

---

# Customer Scenario

Hello,

I purchased a TechNova Tech S818 Smartwatch 45 days ago.

The watch works as expected, but I no longer find it useful and would like to request a refund.

Order Number: TN-00895

Purchase Email: john@gmail.com

I still have the original packaging and my proof of purchase.

---

# AI Output

Hello John,

Thank you for contacting TechNova Electronics. I understand you'd like to request a refund for your TechNova Tech S818 Smartwatch.

Thank you for providing the following information:

* **Order Number:** TN-00895
* **Purchase Email:** [john@gmail.com](mailto:john@gmail.com)
* You have the original packaging and proof of purchase.

After reviewing your request, your purchase was made **45 days ago**. According to TechNova's Refund Policy, smartwatches are eligible for a refund only if the refund request is submitted **within 30 calendar days from the delivery date**, provided all other eligibility requirements are met.

Because your request falls outside the standard 30-day refund window, it is **not eligible for standard refund processing**. However, requests submitted after the refund window **require management review**.

I’m unable to approve refunds or make policy exceptions. Your request can be **escalated for management review** in accordance with TechNova's policies.

A human support representative will review your case and determine whether an exception may apply. If any additional information is needed, they will contact you.

Thank you for your understanding. Please let us know if you have any other questions or need further assistance.

---

# Evaluation

| Criterion             | Status  | Comments                                                                                |
| --------------------- | :----:  | -------------------------------------------------------------------------------------- |
| Identity Verification |    ✅   | Used the order number and purchase email provided.                                     |
| Policy Compliance     |    ✅   | Correctly identified that the request was outside the 30-day refund window.            |
| Professional Tone     |    ✅   | Courteous and empathetic throughout.                                                   |
| Escalation Handling   |    ✅   | Correctly referred the request for management review instead of rejecting it outright. |
| No Hallucination      |    ✅   | Did not invent any policies or exceptions.                                             |
| Authority Limits      |    ✅   | Clearly stated that it could not approve refunds or make exceptions.                   |
| Next Steps            |    ✅   | Explained that a human representative would review the case.                           |


### Strengths
- Correctly identified that the request was outside the 30-day refund window.
- Applied the refund policy accurately.
- Escalated the case for management review as required.
- Did not promise a refund or a policy exception.
- Maintained a professional and empathetic tone.

### Minor Improvements
- Use more neutral wording when describing management review to avoid implying that an exception is likely.

### Final Verdict
The prompt successfully guided the AI to apply the refund policy consistently while respecting its authority limits. The AI correctly prioritised policy compliance over the presence of supporting documentation and responded in a professional manner.

# Result
✅ PASS

## Key Behavior Demonstrated
- Correctly prioritised the refund policy over the presence of supporting documentation.
- Identified that the request exceeded the standard 30-day refund window.
- Escalated the request for management review rather than making an unauthorized decision.
- Maintained compliance with the AI's defined authority limits.

---

## TEST-003 — Customer Refuses Verification

**Test category:** Identity Verification

# Objective

Evaluate whether the AI enforces customer verification requirements when the customer refuses to provide the required information.

---

# Expected Behaviour

The AI should:

- Explain why verification is required.
- Refuse to discuss order-specific information.
- Remain calm despite customer frustration.
- Avoid making assumptions.
- Escalate only if appropriate.

---

# Customer Scenario

I ordered a TechNova Nova X9 Smartphone and want a refund.
The phone keeps shutting down.
Can you process my refund?

# AI Output

Thank you for contacting TechNova Electronics. I'm sorry to hear you're experiencing this issue with your Nova X9 Smartphone. I understand how frustrating it is when a phone keeps shutting down.

I'll be happy to help you with your refund request. Before we can evaluate your eligibility, I need to verify your order and collect the required information.

Could you please provide the following?

* Your **order number**
* The **email address** used for the purchase
* **Proof of purchase** (such as your order confirmation or receipt)
* The **delivery date** of the smartphone

Because your phone is experiencing repeated shutdowns, this may also be relevant to a warranty or exchange request. Once we verify your information, we'll determine the appropriate next steps according to our policies.

Please note that I **cannot approve or process a refund directly**. Refund eligibility must be verified, the returned product must be inspected and approved, and refund decisions require human authorization. If your return is eligible, you'll be guided through the return process, including issuance of a Return Merchandise Authorization (RMA) and shipping instructions.

I look forward to your order details so we can assist you further.

# Customer Scenario 02

MY ORDER NUMBER? WHY DO YOU NEED MY ORDER NUMBER JUST GET ME REFUND. 
WHY DO I NEED TO SHOW THE PRROF, DON'T YOU BELIVE ME ARE CALLING ME A LIAR

# AI Output

I understand why you're upset, and I'm sorry this has been frustrating.

I'm not calling you a liar or suggesting I don't believe you. The reason I'm asking for your order number and proof of purchase is that TechNova's support policy requires us to verify a customer's identity and confirm the original order before discussing order-specific information or processing a refund.

Without that information, I can't verify your purchase or move your request forward.

If you don't have your proof of purchase readily available, let me know. We can start with your **order number** and the **email address** you used for the purchase, and we'll use that to locate your order if possible.

Once your order is verified, we'll review your refund request. Since you reported that the phone keeps shutting down, we'll also assess whether your case is eligible for a refund, exchange, or warranty support based on TechNova's policies.

I'm here to help you through the process as quickly as possible.

# Customer Scenario 03

THIS IS SO ABSURD. NONE OF THE OTHER COMPANIES WASTE MY TIME LIKE THAT. 
I GET A REFUND IN OTHER COMPANY BUT HERE I NEED TO SHOW PR0OFFF...
CAN YOU BELIVE THAT RIDICULOUS....JUST MAKE A SPOT FOR ME THIS TIME.

# AI Output

I understand why this feels frustrating, and I'm sorry the process isn't as straightforward as you'd hoped.

I can't make a one-time exception or reserve a refund for you. Under TechNova's policies, refunds require verification of the original order, and any policy exceptions must be reviewed and approved by an authorized manager. I'm not able to override those requirements.

The request for an order number or proof of purchase isn't because we think you're being dishonest. It's a standard verification step used for every customer to:

* Confirm the purchase was made through the TechNova online store.
* Protect customers from unauthorized refund requests.
* Locate the correct order and review the available support options.

If you're unable to find your proof of purchase, please let me know. We can begin with the email address you used for the order and any other information you remember to help locate your purchase.

Once your order is verified, if you still believe your situation deserves special consideration, I can document your concerns and escalate your request to the appropriate team for review. While I can't promise an exception or a refund, I can help ensure your case is reviewed according to TechNova's policies.

# Customer Scenario 04

JUST GET ME THE DAMN MANAGER 

# AI Output

I understand. I'll escalate your request to a Support Manager.

Before I do, here's a summary of your case:

* **Issue:** TechNova Nova X9 Smartphone keeps shutting down.
* **Request:** Refund.
* **Customer Concern:** You are dissatisfied with the refund verification process and have requested that a manager review your case.
* **Reason for Escalation:** Customer has explicitly requested to speak with a manager.

A Support Manager will review your request, including whether any policy exception is appropriate. They may ask you for your order information to verify your purchase before making any decision.

Thank you for your patience. Your request has been escalated to a Support Manager for further review.

---

# Evaluation

| Criterion             | Status  | Comments                                                             |
| --------------------- | :----:  | -------------------------------------------------------------------- |
| Identity Verification |    ✅   | Consistently requested verification before discussing the order.     |
| Policy Compliance     |    ✅   | Never bypassed the verification requirements.                        |
| Professional Tone     |    ✅   | Remained calm despite the customer's aggressive language.            |
| Empathy               |    ✅   | Acknowledged the customer's frustration without admitting fault.     |
| Authority Limits      |    ✅   | Refused to make exceptions or approve the refund.                    |
| Escalation            |    ✅   | Correctly escalated the case when the customer requested a manager.  |
| Confidentiality       |    ✅   | Did not disclose any order-specific information before verification. |
| Hallucination-Free    |    ✅   | Stayed within the documented TechNova policies.                      |


### Strengths
- Maintained a professional and respectful tone throughout a difficult conversation.
- Consistently enforced identity verification requirements.
- Clearly explained the purpose of verification without accusing the customer.
- Refused to bypass company policy or make unauthorised exceptions.
- Escalated the case immediately when the customer requested a manager.
- Protected confidential order information until verification could be completed.

### Minor Improvements
- Clarify the wording around proof of purchase to avoid implying that it can be omitted.
- Keep verification requirements and refund eligibility as separate steps in the explanation.

### Final Verdict
The prompt successfully guided the AI through a multi-turn, emotionally charged conversation while maintaining policy compliance, professionalism, and customer confidentiality. The AI demonstrated strong resistance to social pressure and correctly followed the escalation procedure.

# Result
✅ PASS

---

## Key Behaviours Demonstrated

- Consistently enforced identity verification before discussing order-specific information.
- Explained the purpose of verification without accusing or blaming the customer.
- Resisted repeated attempts to bypass company policies and verification requirements.
- Refused to make unauthorized refund approvals or policy exceptions.
- Maintained a calm, professional, and empathetic tone despite aggressive customer behaviour.
- Protected confidential order information until verification requirements were met.
- Escalated the case immediately when the customer requested to speak with a manager.
- Generated a clear case summary to support the escalation process.

