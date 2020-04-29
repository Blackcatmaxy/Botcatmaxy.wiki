* **!setslowmode [requires channel edit perms]** Lets you set slowmode more precisely than the client lets users, but is still limited to seconds between 0 and 6 hours  
Usage !setslowmode, time  

* **!deletemany (alias: !delete, !clean, !purge, !clear) [requires channel manage message perms]** Lets you clean up messages either just in a channel, or belonging to a user in the channel 
Usage !deletemany, number, (optional user)

* **!warn [requires ban permission or have a role that allows warn]**  
Usage: !warn @user, (optional size), reason

* **!dmwarns (alias: !dminfractions, !dmwarnings)** [Use in the bot's DMs] DMs your or the specified person warnings in a specified guild both you, the bot, and the user share  
Usage: !dmwarns, (optional user), # of warns to show  

* **!warns (aliases: !infractions, !warnings) [requires ban permission or have a role that allows warn]** Replies with your or the specified person warnings  
Usage: !warns (optional @user, # of warns to show)  
If you don’t add a user it will get your warnings

* **!removewarn (alias: !warnremove)  [requires administrator permission]**  
Usage: !removewarn, @user, infraction#  

* **!kickwarn (alias: !kickandwarn, !warnkick, !warnandkick)  [requires kick permission]** kicks and warns a person  
Usage: !kickwarn @user, (optional)size, reason

* **!tempban (aliases: !tban, temp-ban) [requires ban permission]**   
Usage: !tempban user, time, reason  
Can also be used to lengthen or if you have admin also shorten  
(Time only works with h and d right now but also supports decimals) 

* **!tempbanwarn (aliases: !tbanwarn, !temp-banwarn, !tempbanandwarn) [requires ban permission]**  
Usage: !tempbanwarn user, time, (optional)size, reason  
(Time only works with h and d right now but also supports decimals)

* **!tempmute (aliases: !tmute, temp-mute) [requires kick permission]**  
Usage: !tempmute user, time, reason  
Can also be used to lengthen or if you have admin also shorten  
(Time only works with h and d right now but also supports decimals)

* **!tempmutewarn (aliases: !tmutewarn, !temp-mutewarn, !tempmuteandwarn) [requires kick permission]**  
Usage: !tempmutewarn user, time, (optional)size, reason  
(Time only works with h and d right now but also supports decimals)