This page is where I will keep solutions to any problems I ran into while working on this bot which took too much time to figure out.

1. Google authentication credentials would not work on Heroku
 - Solution: Remove the double quotes from all the environment variables with spaces in them. Apparently you don't need them.