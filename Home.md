This is a repository of the code that was used to create the FipsCrypto.dll. With this code you can create a custom encryption/decryption dll that can be used with Epi Info 7 Desktop. Change the keys, change the algorithm, change the name. Below is a write-up to use the original FipsCrypto.dll file. 

> Epi7 FIPS-compliant cryptographic DLL

> As of 7.1.1.55, you can optionally place the following in your configuration XML:

>    <TextEncryptionModule>
>      <FileName>FipsCrypto.dll</FileName>
>    </TextEncryptionModule>

> This will force Epi Info 7 to use FIPS-compliant encryption and decryption for connection strings. Those FIPS-compliant methods are included in FipsCrypto.dll which now comes with Epi Info 7. Turning this on will break your ability to load existing canvas files, projects, maps, and recent data sources. You can work around the problem for project files by using the ‘Make PRJ’ file routine, which will re-create the PRJ files using the FIPS-compliant encryption scheme.

> To test: Change the Windows Group Policy setting that the user specified in their e-mail (Computer Configuration\Windows Settings\Security Settings\Local Policies\Security Options System cryptography: Use FIPS compliant algorithms for encryption, hashing, and signing), run Epi Info 7, and observe for problems both with and without the FipsCrypto module enabled. You will probably need a subnet machine with admin rights to do this as it may not be possible on CDC-connected hardware.

> Some implementation details for the encryption for users that need to know: FipsCrypto.dll uses Rfc2898DeriveBytes. See http://msdn.microsoft.com/en-us/library/system.security.cryptography.rfc2898derivebytes(v=vs.100).aspx for more details on how Rfc2898DeriveBytes works. The DLL is not obfuscated.
