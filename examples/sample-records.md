
# Illustrative Customer Records

The following records are entirely synthetic and demonstrate the types of inconsistencies that can occur during customer identity resolution.

| Record ID | Name | Email | Phone |
|---|---|---|---|
| C001 | John Smith | john.smith@email.com | 9876543210 |
| C002 | John A. Smith | john.smith@email.com | 9876543210 |
| C003 | J Smith | jsmith@email.com | 9876543210 |
| C004 | Sarah Miller | sarah@email.com | 9123456780 |

## Matching Considerations

- C001 and C002 have matching contact details with a name variation.
- C003 illustrates a possible identity match despite differences in name and email representation.
- C004 represents a separate customer record.

These examples illustrate record-linkage challenges only. They are not outputs from the original production pipeline.

## Purpose

This example demonstrates why identity resolution may require multiple matching approaches rather than relying exclusively on exact attribute comparisons.
