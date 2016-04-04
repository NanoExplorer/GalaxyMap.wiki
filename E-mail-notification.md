# Setting up email notification

The velocity correlation function can take a while to complete, so sometimes it's convenient to get a notification when it's done (especially if you're running it in headless mode.)



If you use Gmail, all you need to do to set it up is to make a file in the same directory as velocity_correlation.py and call it mail.json. This will be a json file containing two things: an array of sender email address and password (strings) and a receiving email address. 

###Example mail.json
```
[ ["***@gmail.com",
    "ABC123"]
   "recieving_email@wherever"
]
```

For the recieving email, I use the email address of my phone number so that I get a text message instead.

If you do not use Gmail, you will have to manually edit your server settings into the sendMessage function near the end of the python file.

Lastly, run velocity_correlation with the -n flag to be notified upon the termination of the program.