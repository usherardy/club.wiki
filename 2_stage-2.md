

![](https://github.com/usherardy/club/blob/master/sendmsgactivity.png)
![](https://github.com/usherardy/club/blob/master/Creategroup.png) 


<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Use Case 1: User-to-User Anonymous Messaging</title>
    <style>
        body {
            font-family: Arial, sans-serif;
            margin: 20px;
        }
        h2 {
            color: #333;
        }
        h3 {
            color: #555;
        }
        ul {
            list-style-type: none;
            padding: 0;
        }
        li {
            margin-bottom: 10px;
        }
    </style>
</head>
<body>

    <h2>Use Case 1: User-to-User Anonymous Messaging</h2>
    
    <h3>Name and no.</h3>
    <p>User-to-User Anonymous Messaging</p>
    
    <h3>Brief Description</h3>
    <p>This use case describes the process of users sending anonymous messages to each other through the messaging platform</p>
    
    <h3>Actor(s)</h3>
    <ul>
        <li>Primary Actor: Registered User</li>
        <li>Secondary Actor: Backend Server</li>
    </ul>
    
    <h3>Flow of Events</h3>
    
    <h4>Basic Flow</h4>
    <ol>
        <li>User logs in.</li>
        <li>User searches for another user.</li>
        <li>User composes an anonymous message.</li>
        <li>User sends the message.</li>
        <li>Backend processes and encrypts the message.</li>
        <li>Message is stored in the database.</li>
    </ol>
    
    <h4>Alternate Flows</h4>
    <ul>
        <li><strong>Recipient Not Found:</strong> If the recipient is not found, the user receives a notification.</li>
    </ul>
    
    <h3>Pre-Conditions</h3>
    <ul>
        <li><strong>Register user:</strong> User is registered and logged into the system. The recipient user exists in the system.</li>
    </ul>
    
    <h3>Post-Conditions</h3>
    <ul>
        <li>The message is successfully stored in the database.</li>
        <li>Both the sender and the recipient receive a confirmation of the message.</li>
    </ul>
    
    <h3>Extension Points</h3>
    <p>None for this use case.</p>

    <h2>Use Case 2: Group Feedback for Company Managers</h2>
    
    <!-- Use Case 2 Details Go Here -->


![](https://github.com/usherardy/club/blob/master/Assign%20feedback%20provider%20to%20a%20group.jpg)
![](https://github.com/usherardy/club/blob/master/Unassign%20feedback%20provider%20from%20a%20group.jpg)

