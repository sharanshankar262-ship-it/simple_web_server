# EX01 Developing a Simple Webserver

# Date:8.12.2026
# AIM:
To develop a simple webserver to serve html pages and display the configuration details of laptop.

# DESIGN STEPS:
## Step 1:
HTML content creation.

## Step 2:
Design of webserver workflow.

## Step 3:
Implementation using Python code.

## Step 4:
Serving the HTML pages.

## Step 5:
Testing the webserver.

# PROGRAM:
    <html>
    <head>
        <title>My Simple Web Server</title>
        <style>
            body {
                margin: 0;
                font-family:Arial,sans-serif;
                background: linear-gradient(135deg, #667eea, #764ba2);
                display: flex;
                justify-content: center;
                align_items: center;
                height: 100vh;
            }
            .card {
                background: white;
                padding: 40px;
                border-radius: 20px;
                text_align: center;
                box-shadow: 0 10px 30px r gba(0,0,0,0.3);
                width: 400px;
            }
            h1 {
                color: #764ba2;
                font-size: 28px;
            }
            p {
                color: #555;
                font-size: 17px;
    
        }
        .btn {
            background: #764ba2;
            color: white;
            padding: 12px 25px;
            border: none;
            border-radius: 10px;
            font-size: 16px;
            cursor: pointer;
            margin-top: 15px;
        }
        .btn:hover {
            background: #667eea;
        }
        .footer {
            margin-top: 20px;
            font-size: 13px;
            color: #999;
        }
    </style>
    </head>
    <body>
        <div class="card">  
            <h1>My Simple Web Server</h1>
            <p>Hello! This is my Simple Web Server Experiment.</p>
            <p>Server is running on <b>Port 8000</b></p>
            <button class="btn" onclick="alert('server Working Successfully!')">Click Me</button>
            <div class="footer">Created using HTML + CSC  + python</div>
        </div>
    </body>
    </html>


# OUTPUT:
<img width="1040" height="573" alt="Screenshot 2026-12-08 121908" src="https://github.com/user-attachments/assets/c33c0795-3566-4ca0-88fc-ee9748035bad" />





# RESULT:
The program for implementing simple webserver is executed successfully.
