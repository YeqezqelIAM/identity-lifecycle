# Identity Lifecycle Management in Microsoft Azure's Entra ID <p align="center">
<img width="600" height="400" alt="image"
src="https://github.com/user-attachments/assets/14806b36-bc52-44a8-a825-615241d884e0" />
</p>
<h1>Identity Lifecycle Management - Joiner, Mover, Leaver (Azure)</h1>
This tutorial outlines the process of Identity Lifecycle of user accounts; Joiner, Mover, Leaver in
Entra ID.<br />
<h2>Environments and Technologies Used</h2>
- Microsoft Azure Entra ID
<h2>Operating Systems Used </h2>
- Windows 11
<h2>Joiner</h2>
<p>
<img width="955" height="374" alt="Screenshot 2026-06-25 103438" src="https://github.com/user-attachments/assets/c8d561db-3a9b-4745-a72d-32ca6eda805d" 

</p>
<p>
User's that have Joined organization.
</p>
<br />
<h2>Mover</h2>
<p>
<img width="944" height="334" alt="Screenshot 2026-06-25 104205" src="https://github.com/user-attachments/assets/c8427346-fdf0-4eba-ac3f-299b83755c3c" 
 

<p>
<img width="952" height="330" alt="Screenshot 2026-06-25 104356" src="https://github.com/user-attachments/assets/44548164-c813-4256-a3c3-70a91635f911" 

</p>
<p>
User that has transfered to another department in organization. Went from IT to HR.
</p>
<br />
<h2>Leaver</h2>
<p>
<img width="943" height="371" alt="Screenshot 2026-06-25 104604" src="https://github.com/user-attachments/assets/fbfe5e5b-1357-45e4-be3d-d975fa15a3b6" 

</p>
<p>
User that has left the organization.
</p>
<br />


---

## Security objective and validation plan

**Joiner mover leaver lifecycle.** The lab presents an IAM administrative workflow relevant to secure access and identity operations.

### Existing evidence

The original README describes: Joiners, an IT-to-HR mover and a leaver discussed. The public rendered README contains 5 image element(s). Preserve original evidence after redaction; this addendum does not claim an additional verified result.

### Enhancement

Add before/after access reconciliation and automation plan.

### Proposed reproduction and validation

1. Obtain approval for an isolated lab and disposable test accounts.
2. Compare approved memberships before and after join, transfer and departure.
3. Capture pre-change and post-change state and correlate available audit events with the lab test.
4. Test an unapproved or unsupported case and record whether access is denied or routed for review.
5. Remove only temporary lab-created access/resources after approval; document cleanup.

| Control | Expected | Actual |
|---|---|---|
| Authorized test | Approved scope only | Not run |
| Negative test | Unapproved access not granted | Not run |
| Evidence | Relevant change and outcome traceable | Not run |
| Cleanup | Temporary lab access removed | Not run |

Keep screenshots free of personal identifiers, IPs, tenant IDs, phone numbers, credentials, authentication details and system secrets. Use least privilege. Record real outcomes, not illustrative expected results.
