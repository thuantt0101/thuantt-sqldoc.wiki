# 
* 
```

USE OPS

GO


		DECLARE @HelpText TABLE
		(
			Val NVARCHAR(MAX)
		);

		DECLARE @sp_names TABLE
		(
			ID INT PRIMARY KEY IDENTITY,
			Name NVARCHAR(128)
		);
		
		DROP TABLE #T_SP_INCLUDE;
		CREATE TABLE  #T_SP_INCLUDE(SP_NAME NVARCHAR(200));

		DECLARE @sp_count INT,
				@count INT = 0,
				@sp_name NVARCHAR(128),
				@text NVARCHAR(MAX);

		INSERT  @sp_names
		SELECT  name
		FROM    sys.Procedures;


		
		
		


		--SET @sp_count = (SELECT COUNT(1) FROM sys.Procedures);
		SET @sp_count = (SELECT COUNT(*) FROM @sp_names);
		
		WHILE (@sp_count > @count)
		BEGIN

			SET @count = @count + 1;
			SET @text = N'';

			SET @sp_name = (SELECT  name
							FROM    @sp_names
							WHERE   ID = @count);			

			INSERT INTO @HelpText 
				EXEC sp_HelpText @sp_name;
				

			SELECT  @text = COALESCE(@text + ' ' + Val, Val)
					FROM    @HelpText;
			
			DELETE FROM @HelpText;

			IF @text LIKE N'%applications.dbo.%'
			BEGIN
				
				INSERT INTO #T_SP_INCLUDE(SP_NAME)
					SELECT  name 
							FROM    @sp_names
							WHERE   ID = @count;
												
				PRINT(@text);
			
			END
			--ELSE --Not found, should be added.
			--BEGIN
			--	SET @text = REPLACE(@text, N'Mã Minh Khoa', 'OPS');

			--	DECLARE @Find NVARCHAR(255);
			--	SET @Find = 'BEGIN';

			--	--SET @text = STUFF(@text, CHARINDEX(@Find, @text), LEN(@Find), @Find + CHAR(13) + CHAR(10) + SPACE(4) + 'SET NOCOUNT ON;');
			--	--PRINT('THUANT')
			--	--PRINT(@text);
			--	--EXECUTE sp_executesql @text;
			--END
			
		END

SELECT * FROM  #T_SP_INCLUDE;
```