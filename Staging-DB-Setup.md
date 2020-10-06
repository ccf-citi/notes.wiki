This page exists to document the setup of the SQL Server on a Linux EC2 18.02 Ubuntu instance.

I am following the [documentation](https://docs.microsoft.com/en-us/sql/linux/quickstart-install-connect-ubuntu?view=sql-server-ver15) provided by Microsoft. If I deviate from these instructions, I will make notes here.

---

I had some issues with foreign keys on the `Physical Sample` table. I resolved to forgo `ON DELETE CASCADE ON UPDATE CASCADE` and use `ON DELETE NO ACTION ON UPDATE NO ACTION`.

```
Msg 1785, Level 16, State 1, Server ip-172-31-33-143, Line 1
Introducing FOREIGN KEY constraint 'FK_Physical_Sample_Patient' on table 'Physical_Sample' may cause cycles or multiple cascade paths. Specify ON DELETE NO ACTION or ON UPDATE NO ACTION, or modify other FOREIGN KEY constraints.
Msg 1750, Level 16, State 1, Server ip-172-31-33-143, Line 1
Could not create constraint or index. See previous errors.
```

