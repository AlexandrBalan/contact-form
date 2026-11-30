# Contact Form

A website with a contact form that saves messages to a MySQL database. It has server-side validation to check what people type in, and an admin login so only I can see the messages. The site also shows images of my projects.

## Deployed URL

http://64.23.153.51:3002/

## Features

- Contact form with server-side validation
- Messages saved in a MySQL database
- Admin login to view submissions
- Project images on the site

## Built With

- Node.js
- Express
- EJS
- MySQL
- CSS

## How to Run It Locally

1. Clone the repo
   ```
   git clone https://github.com/AlexandrBalan/contact-form.git
   ```
2. Go into the folder
   ```
   cd contact-form
   ```
3. Install the packages
   ```
   npm install
   ```
4. Make a MySQL database called `contact_form`, then create a `.env` file in the main folder with this:
   ```
   DB_HOST=localhost
   DB_USER=your_mysql_username
   DB_PASSWORD=your_mysql_password
   DB_NAME=contact_form
   ```
5. Start the app
   ```
   node app.js
   ```
6. Open `http://localhost:3000` in your browser
