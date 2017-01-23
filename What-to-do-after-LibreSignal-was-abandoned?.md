# Migrate to [Conversations](https://github.com/siacs/Conversations) app
1. Install Conversations from F-Droid.

2. Choose a server with good XEP support. A server comparison table is available here: https://gultsch.de/compliance.html
The last XEP (XEP-0357: Push Notifications) is of no interest since it is the ability of the server to send GCM messages for push notifications and if you were using LibreSignal, you obviously don't need it... You can also host your own server with [Prosody](https://prosody.im/) 😄 .

3. Create an account on the chosen server.

4. Tell your contacts about your new account.

5. Make sure you use OMEMO encryption. You can activate it from the padlock menu.

6. On your PC you can use [Gajim](https://gajim.org/) with the [OMEMO plugin](https://github.com/omemo/gajim-omemo).

Note 1: If some of your contacts have an iBad device, they can use The ChatSecure iOS 4.0 beta on/from TestFlight. It supports OMEMO.

Note 2: If you need any help, people in the Conversation [conversations@conference.siacs.eu](xmpp:conversations@conference.siacs.eu?join) and Prosody [prosody@conference.prosody.im](xmpp:prosody@conference.prosody.im?join) rooms can help you. You can also contact me (my XMPP/JID is in my BIO on my Github page).

Note 3: For voice calls, you can use [Ring](https://ring.cx/).

# Use Signal with the microG GmsCore (FLOSS library that replaces Google Play Services)
See: https://o9i.de/2015/10/23/howto-gmscore.html

# Migrate to Signal
How you will do that depends on from where you installed LibreSignal.

## From LibreSignal from the Eutopia experimental repo
1. Install Oandbackup (You can get it from F-Droid)
2. Backup LibreSignal with Oandbackup
3. Uninstall LibreSignal
4. Install Signal
5. Restore app data with Oandbackup
6. Launch Signal and register it. It will say it will create keys but don't worry your keys and sessions won't change. It's actually just registering with GCM because LS didn't register with GCM.

### What to do if Oandbackup doesn't work on CM13?
To fix Oandbackup you need to go to settings --> busybox and enter: /system/bin/toybox

## From LibreSignal from the F-Droid archive repo
### TODO: WRITE THAT.