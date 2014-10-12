Once you've used the Protect-Data command, you get back a custom object which contains all of the information needed to decrypt the payload, provided the caller can provide the correct certificate / private key, or password (depending on what parameters were used when Protect-Data was called.)

You may wish to add new certificates or passwords to this encrypted data later, or remove certificates / passwords that were originally used.  These operations are covered by the `Add-ProtectedDataCredential` and `Remove-ProtectedDataCredential` commands, which have the following syntax:

```
Add-ProtectedDataCredential -InputObject <Object> -Certificate <X509Certificate2> [-UseLegacyPaddingForDecryption] [-NewCertificateThumbprint <string[]>] [-NewCertificate <X509Certificate2[]>] [-UseLegacyPadding] [-NewPassword <securestring[]>] 
[-PasswordIterationCount <int>] [-SkipCertificateVerification] [-Passthru] [<CommonParameters>]

Add-ProtectedDataCredential -InputObject <Object> -CertificateThumbprint <string> [-UseLegacyPaddingForDecryption] [-NewCertificateThumbprint <string[]>] [-NewCertificate <X509Certificate2[]>] [-UseLegacyPadding] [-NewPassword <securestring[]>] 
[-PasswordIterationCount <int>] [-SkipCertificateVerification] [-Passthru] [<CommonParameters>]

Add-ProtectedDataCredential -InputObject <Object> -Password <securestring> [-NewCertificateThumbprint <string[]>] [-NewCertificate <X509Certificate2[]>] [-UseLegacyPadding] [-NewPassword <securestring[]>] [-PasswordIterationCount <int>] 
[-SkipCertificateVerification] [-Passthru] [<CommonParameters>]


Remove-ProtectedDataCredential [-InputObject] <Object> [[-CertificateThumbprint] <string[]>] [[-Certificate] <X509Certificate2[]>] [[-Password] <securestring[]>] [-Passthru] [<CommonParameters>]
```

In both of these commands, the `-InputObject` parameter accepts an object that was created by `Protect-Data` earlier, and this object may be piped in.

As you can see, `Add-ProtectedDataCredential` has a set of parameters that is essentially a combination of those used in `Protect-Data` and `Unprotect-Data`.  The `-Certificate`, `-CertificateThumbprint`, or `-Password` parameters are used to decrypt the key information from the original protected data, and the `-NewCertificate`, `-NewCertificateThumbprint`, and `-NewPassword` parameters are used to specify the new certs or passwords that are to be added.  Aside from that, all of the parameters do the same things as the parameters of the same names in `Protect-Data` and `Unprotect-Data`, with one exception.  `Add-ProtectedDataCredential` has a `-Passthru` switch, which causes the ProtectedData object to be output on the pipeline.  By default, this command just modifies the object in memory and produces no output, similar to `Add-Member`.

`Remove-ProtectedDataCredential` is much simpler; just specify the input object and the password, certificate or thumbprint that you want to remove, and it'll be done.  Like with `Add-ProtectedDataCredential`, `Remove-ProtectedDataCredential` has a `-Passthru` switch.
