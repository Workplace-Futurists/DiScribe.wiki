## Entity design
[DiScribeDB_EERD.pdf](uploads/75e569120b733f30e734b0558a7709b4/DiScribeDB_EERD.pdf)

![image](uploads/64a8dc3974494bd3ca5e7d00d76df52e/image.png)

&nbsp;
## Stored procedures 
* `dbo.stpCreateUser(@FirstName, @LastName, @Email, @ProfileGUID, @AudioSample, @TimeStamp, @Password, out @RowID)`   Creates the user record with the user's audio sample and outputs record PK.
   * `@FirstName: nvarchar(50)`- The user's first name
   * `@LastName: nvarchar(50)`- The user's last name
   * `@Email: nvarchar(254)`- The user's email address
   * `@ProfileGUID: nvarchar(128)`- GUID of the associated Azure Speaker Recognition profile  created with API endpoint
   * `@AudioSample: varbinary(max)`- Audio data of any format, depending on client requirements 
   * `@TimeStamp: datetime`- (optional) Time and date at which this record was created
   * `@Password: nvarchar(100)`- (optional) Password for this user
   * `@RowID: INT`- The PK of the record that was created.

&nbsp;

* `dbo.stpDeleteUser(@email, out @result)`   Deletes the associated record for this email address and outputs BIT 1 (equivalent to true) if the record exists, else returns 0 (equivalent to false).
   * `@email : nvarchar(254)`- The user's email address
   * `@result: BIT`- Result of the delete operation

&nbsp;

* `dbo.stpLoadUser(@email)`   Loads the user record with the associated email, if such a record exists, else outputs an empty result
   * `@email: nvarchar(254)`- The user's email address

&nbsp;

* `dbo.stpUpdateUserByEmail(@LookupEmail, @FirstName, @LastName, @Email, @ProfileGUID, @AudioSample, @TimeStamp, @Password, out @RowID)`    Updates the user record associated with the lookupEmail in @LookupEmail and outputs the PK, else outputs -1
   * `@LookupEmail: nvarchar(254)`- The user's email
   * `@FirstName: nvarchar(50)`- The user's first name
   * `@LastName: nvarchar(50)`- The user's last name
   * `@Email: nvarchar(254)`- The user's email address
   * `@ProfileGUID: nvarchar(128)`- GUID of the associated Azure Speaker Recognition profile created with API endpoint
   * `@AudioSample: varbinary(max)`- Audio data of any format, depending on client requirements 
   * `@TimeStamp: datetime`- (optional) Time and date at which this record was updated
   * `@Password: nvarchar(100)`- (optional) Password for this user
   * `@RowID: INT`- The PK of the record that was updated.