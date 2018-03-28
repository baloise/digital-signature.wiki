# How it works

The macro allows to insert a contract into a confluence page and to sign that contract.

A contract consists of a title and a body. The body must have a minimum length of 10 characters.

Once the contract is signed the contents can not be modified any more. To ensure this the contract is stored outside of the confluence page, see [issue #1](https://github.com/baloise/digital-signature/issues/1). A unique key is calculated base on the title, body and containing page id.
 
This means, as soon as you change the content or title of the contract or you copy it to a different page you will loose all signatures.
When you restore (page history) to a signed state, signatures reappear. When you copy the same contract twice to the same page they signature of one contract will be applied to all of them. 

Please be aware the containing page can still be modified so the signature only applies to the content inside macro title and body. You don't sign the page but the content of the contract.

# Macro paramters

## signers

List of named users who can sign the contract. Is merged with _signerGroups_ and inherited signers.

## signerGroups

Group of users who can sign the contract.  Is merged with named _signers_ and inherited signers.
Please be aware this has impact on performance with large groups - consider using _maxSigners_.

Enter * (star) to [let any logged in user sign](https://github.com/baloise/digital-signature/issues/15). This disables the calculation of missing signatures and removes performance penalty for big groups.

There is no group picker, you need to enter the exact group names. Several names can be comma separated. 
You might prefer to protect the entire page and use the inheritance feature. If you protect the page you can also enter * as group name so that anybody who can see the page can sign. 

## inheritSigners

Same functionality as _signers_ and _signerGroups_ but inherited from the containing page.

## maxSignatures

Maximum number of signatures to accept. Existing signatures are not removed.

Set to 0 (zero) to [disable signing ](https://github.com/baloise/digital-signature/issues/16) without modifying the signers.

# notified

Named users to be notified when a contract is signed.
Notification is send through confluence built in notification system and per email if an SMTP server is configured.


# Wiki markup
...tbd

# Notification
...tbd

# Export 
...tbd