
### Packages Collection
- `packageId`: Unique identifier for the package.
- `packageName`: Name of the package.
- `description`: Detailed description of the package.
- `price`: Price of the package.
- `features`: List of features or services included in the package.
- `createdAt`: Timestamp of package creation.
- `updatedAt`: Timestamp of the last update to the package.

### Payments Collection
- `paymentId`: Unique identifier for the payment.
- `userId`: Identifier linking the payment to a specific user.
- `packageId`: Identifier linking the payment to a specific package.
- `amount`: Amount paid.
- `status`: Payment status (e.g., Pending, Approved, Rejected).
- `paymentMethod`: Method of payment, e.g., "OMT".
- `paymentDetails`: Object containing details specific to the OMT payment, such as:
  - `omtTransactionId`: OMT transaction ID.
  - `payerName`: Name of the person who made the payment.
  - `payerPhone`: Phone number associated with the payment.
  - `paymentDate`: Date when the payment was made.
  - `attachmentUrl`: URL to the proof of payment (receipt image or document).
- `createdAt`: Timestamp of payment initiation.
- `approvedAt`: Timestamp of payment approval (if applicable).

### Approval Collection (Optional)
- `approvalId`: Unique identifier for the approval entry.
- `paymentId`: Linked payment identifier.
- `userId`: User identifier for whom the approval is granted.
- `packageId`: Package identifier that is approved.
- `approvalStatus`: Status of the approval (e.g., Approved, Pending, Rejected).
- `reviewedAt`: Timestamp when the approval status was reviewed or updated.
- `notes`: Any notes or comments related to the approval process.

This schema is designed to be flexible and can be adjusted based on the specific requirements of your platform, such as additional user details, package customization options, or payment and approval workflow nuances. When designing your NoSQL database schema, consider the queries you will need to run frequently and structure your documents to facilitate efficient data retrieval and updates.