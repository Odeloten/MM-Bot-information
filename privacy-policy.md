# Privacy Policy

_Last updated: December 2026_

## 1. Overview
This Privacy Policy explains how this Discord bot ("the Bot") collects, uses, and protects information. Data collection is limited to what the Bot's features need.

## 2. Information Collected
The Bot may collect and store:

- **Account information:** your Discord user ID and username, and your Minecraft username and UUID.
- **Linked accounts:** which Minecraft account you have linked to your Discord account, and when.
- **Game statistics:** Hypixel statistics used for session tracking, session history, weekly stats, and leaderboards.
- **Wallpapers:** images you submit for your stat cards, with submission and approval times.
- **Command logs:** the command used, the options you entered, your Discord username and ID, the server and channel, and the time. Error details are logged if a command fails.
- **Server information:** server and channel identifiers. If the Bot is added to a server that is not whitelisted, the server's name, ID, owner, and member count are logged.
- **Moderation records:** IDs of users banned from the Bot, and Minecraft usernames and UUIDs of players listed as cheaters.

The Bot does not collect passwords, email addresses, or IP addresses.

## 3. How Data Is Used
Data is used only for:

- Providing bot features, such as stats, sessions, leaderboards, wallpapers, and account linking
- Managing access and whitelisted servers
- Fixing errors and detecting abuse

Your data is **never sold or rented**.

## 4. Third-Party Services
The Bot uses these services. Only what each service needs for a request, such as a Minecraft username or UUID, is sent to it.

- **Discord**: running the Bot. Command logs and submitted wallpapers are also posted in Discord channels used to run the Bot.
- **Hypixel API**: player statistics
- **Mojang API**: Minecraft usernames and UUIDs
- **VZGE, Visage, and Crafatar**: player skin images
- **Skyza**: stat score leaderboards. The Bot only downloads leaderboards and does not send user data to Skyza.

The Bot's data is stored in a hosted MongoDB database. Each service has its own privacy policy.

## 5. Data Retention and Deletion
Data is kept only as long as it is needed to operate the Bot.

- **Session history:** normally, only your 20 most recent sessions are kept. Sessions that were pinned are kept until deletion is requested.
- **`/unlink`:** removes your account link and your current session. It does not remove session history or wallpapers.
- **`/wallpaper remove`:** removes your live wallpaper.

To have the rest of your data deleted, contact the bot owner on Discord.

## 6. Security
Reasonable measures are taken to prevent unauthorized access, but no system can be guaranteed to be completely secure.

## 7. Changes
This policy may be updated. The date at the top shows when it was last changed.

## 8. Contact
For questions or data requests, contact the bot owner (**odel.**) on Discord.

Kolla innan du publicerar:
- /unlink: boten svarar "Your session data has been removed", men sessionshistoriken och eventuell wallpaper ligger kvar. Policyn beskriver hur det fungerar nu.
- Dataradering: policyn lovar radering på begäran. Då behöver du ta bort datan manuellt i MongoDB, och även i Discord-loggarna.
- MongoDB: jag skrev "hosted" eftersom jag inte har kollat var databasen ligger. Ändra om det inte stämmer.
