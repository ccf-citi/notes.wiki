This page exists to document the SQL Server used for staging on a Linux EC2 18.02 Ubuntu instance.

I am following the [documentation](https://docs.microsoft.com/en-us/sql/linux/quickstart-install-connect-ubuntu?view=sql-server-ver15) provided by Microsoft. If I deviate from these instructions, I will make notes here.

---

I had some issues with foreign keys on the `Physical Sample` table. I resolved to forgo `ON DELETE CASCADE ON UPDATE CASCADE` and use `ON DELETE NO ACTION ON UPDATE NO ACTION`.

```
Msg 1785, Level 16, State 1, Server ip-172-31-33-143, Line 1
Introducing FOREIGN KEY constraint 'FK_Physical_Sample_Patient' on table 'Physical_Sample' may cause cycles or multiple cascade paths. Specify ON DELETE NO ACTION or ON UPDATE NO ACTION, or modify other FOREIGN KEY constraints.
Msg 1750, Level 16, State 1, Server ip-172-31-33-143, Line 1
Could not create constraint or index. See previous errors.
```

---

I needed to make changes to primary keys and foreign keys. To do this, I would remove the FK check, make the changes, and reinstate the check. I used this [guide](https://sqlwithmanoj.com/2010/12/21/update-statement-conflicted-with-the-reference-constraint/) to do this, as well as the Microsoft SQL Server [docs](https://docs.microsoft.com/en-us/sql/relational-databases/tables/tables?view=sql-server-ver15).
