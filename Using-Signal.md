## Passphrase

You can choose to lock Signal and messages with a passphrase. Local security of your messages depends on the strength of this passphrase, so make it good.  Signal can be configured to cache this passphrase in memory for as long as its running, or for a specific length of time, so you won't need to be constantly re-entering it in order to access or send messages.  This passphrase cannot be recovered if it is lost.

### Lost Passphrase

A lost passphrase cannot be recovered. To continue using Signal when a password has been lost the app must be uninstalled and reinstalled, and all messages will be lost.

## Secure Storage

All text messages are encrypted with your passphrase before being stored.  This encryption includes the bodies of the text messages themselves, but the destination information is currently **not** encrypted.

## Secure Messaging

Signal automatically detects when a message is received from another Signal user and prompts you to initiate a secure session. A lock icon will also be displayed next to each encrypted message received, in order to confirm that it was transmitted securely. Regular SMS and MMS messages are not encrypted. The compose field, send/attachment button and the lock in the message will denote the transport method.

## Verifying Keys

It is prudent to verify the identity key of conversation's recipient, in order to ensure that no "man in the middle" attack has occurred.  From the menu in a conversation, select "Conversation Settings" --> "Verify Identity."  This will present you with an option to manually verify the recipient key's fingerprint, or to verify it by QR code scanning.  If you're physically located in the same space as the recipient, you can select QR code scanning to quickly verify each-other's fingerprints.  If you're remotely located, you can manually read the fingerprints to each-other over the phone.

## Backing Up Messages

Encrypted backup is not supported at the moment. But you can check out [Backup and restore Signal messages](https://github.com/WhisperSystems/TextSecure/wiki/Backup-and-restore-Signal-messages) to try another way to transfer the encrypted data.

## Quickly Delete All Messages

All messages can be deleted when starting at the conversation list using four steps:

1. Press and hold on any message/conversation
2. In the bottom right, press the "Select All" icon
3. In the bottom left, press the "Delete" icon
4. Press the "Delete" button on the warning dialog box

## Other

Once Signal has been set up, you may wish to disable the default Messaging application. This will prevent problems between the two applications, as well as ensure your SMS and MMS messages are encrypted upon receipt (assuming a secure passphrase has been set).  To do this, either tap on the blue banner prompt at the top of the screen which reads "Use as default SMS app" (the banner is seen when first opening Signal, and can be permanently dismissed), or go to *Settings* > *SMS and MMS* and tap 'SMS Disabled'.  To undo this, go to the device's 'Settings' app, then tap 'Apps.'  From there, tap the gear icon in the upper right corner, then tap 'Default Apps.'  Once there, you'll see the default apps for the browser app, phone app, and SMS app.  Once you tap 'SMS app', you should be presented with a choice of any other messaging app currently installed on the device, which you can then make default (undo procedures may vary slightly by device).