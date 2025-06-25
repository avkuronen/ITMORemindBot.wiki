Welcome to the ITMORemindBot wiki!

Here is the Telegram bot that can remind about tasks to ITMO students.
The idea of this bot came to my head when I'd got a lot of studying debts. I did not know how to resolve the problem when I forget about the tasks. The notes do not help with it, because when adding new ones the old ones go to the end of the list and can be easily be forgotten. In ITMO, there are many students that constantly face the same problem. So creating such project is necessary to help myself and another students to resolve this.

This bot offers 3 general functions:
- adding tasks
- deleting tasks
- marking them as done or undone
- reminding about them every 6 hours
I think the last function is the killer-feature, as developers love to say. I have seen no bots with this function that would be specially for students, so this bot is unique for this.

It uses sqlite3 database for storing the data about the task a user has to have been done by the deadline. The library for creating bots is `python-telegram-bot`. It is asynchronous so the bot theoretically can stand large loads and high amount of users.