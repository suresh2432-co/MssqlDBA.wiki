Welcome to the MssqlDBA wiki!

--To find login group name:

EXEC xp_logininfo 'gsm1900\xxxxx','all';
GO

--To find list of members:

EXEC xp_logininfo 'GSM1900\xxxxx','members';
GO

