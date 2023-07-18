Prerequisite: you are connected to the vpn and have access to the Database

Execute SQL:

```sql
DELETE FROM "Job" WHERE "Job".id > 1;
DELETE FROM "Invitation" WHERE "createdByProfileId" NOT IN(1,2) AND "forSafeAddress" != '0xde374ece6fa50e781e81aac78e811b33d16912c7';
DELETE FROM "Membership" WHERE id > 1;
DELETE FROM "Tag";
DELETE FROM "Profile" WHERE "Profile"."id" > 2;
```