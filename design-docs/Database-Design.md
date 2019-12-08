## Entity design
[DiScribeDB_EERD.pdf](uploads/75e569120b733f30e734b0558a7709b4/DiScribeDB_EERD.pdf)

## Stored procedures 
* `dbo.stpCreateUser(@FirstName, @LastName, @Email, @ProfileGUID, @AudioSample, @TimeStamp, @Password, out @RowID)`   Creates the user record with the user's audio sample.
      * `@FirstName: nvarchar(50)`
      * `@LastName: nvarchar(50)`
      * `@Email: nvarchar(254)`
      * `@ProfileGUID: nvarchar(128)`
      * `@AudioSample: varbinary(max)`
      * `@TimeStamp: datetime`
      * `@Password: nvarchar(100)`
      * `@RowID: INT

*`dbo.stp`
