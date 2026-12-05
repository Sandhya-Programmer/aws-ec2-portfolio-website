CLOUD PORTFOLIO WEBSITE

Files:
- index.html: website content
- style.css: layout, colors, responsive design
- script.js: mobile navigation and footer year

Preview:
Open index.html in a web browser.

Before publishing:
- Replace the LinkedIn URL in index.html with your own profile URL.
- Check the name and project details.
- Add an email address only if you want it publicly displayed.

Deploy on Amazon Linux 2023 with Apache:
1. Connect to your EC2 instance.
2. Run:
   sudo dnf update -y
   sudo dnf install httpd -y
   sudo systemctl enable --now httpd
3. Copy index.html, style.css, and script.js into /var/www/html/
   (WinSCP can be used to transfer the files.)
4. Set readable file permissions:
   sudo chmod 644 /var/www/html/index.html /var/www/html/style.css /var/www/html/script.js
5. In the EC2 security group, allow inbound HTTP, TCP port 80, from 0.0.0.0/0.
6. Open http://YOUR-EC2-PUBLIC-IP in your browser.

Keep SSH (port 22) restricted to your own IP. Never upload private keys or passwords to the website.
