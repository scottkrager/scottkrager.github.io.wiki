# Added to mitigate CVE-2017-8295 vulnerability
UseCanonicalName On

<VirtualHost *:80>
        ServerAdmin webmaster@localhost

        ServerName $domain
        ServerAlias www.$domain

        DocumentRoot /var/www/html

        <Directory /var/www/html/>
            Options FollowSymLinks
            AllowOverride All
            Require all granted
        </Directory>

        ErrorLog ${APACHE_LOG_DIR}/error.log
        CustomLog ${APACHE_LOG_DIR}/access.log combined
</VirtualHost>


<VirtualHost *:80>
    # The primary domain for this host
    ServerName qualitychinesegoods.com

    DocumentRoot /var/www/qcg
    <Directory /var/www/qcg>
        Require all granted
        # Allow local .htaccess to override Apache configuration settings
        AllowOverride all
    </Directory>
    # Enable RewriteEngine
    RewriteEngine on
    RewriteOptions inherit
    #Logs
    ErrorLog ${APACHE_LOG_DIR}/qcg_error.log
    CustomLog ${APACHE_LOG_DIR}/qcg_access.log combined


    # Block .svn, .git
    RewriteRule \.(svn|git)(/)?$ - [F]

    # Recommended: XSS protection
    <IfModule mod_headers.c>
        Header set X-XSS-Protection "1; mode=block"
        Header always append X-Frame-Options SAMEORIGIN
    </IfModule>
</VirtualHost>


<VirtualHost *:80>
    # The primary domain for this host
    ServerName scottsreview.com

    DocumentRoot /var/www/scottsreview
    <Directory /var/www/scottsreview>
        Require all granted
        # Allow local .htaccess to override Apache configuration settings
        AllowOverride all
    </Directory>
    # Enable RewriteEngine
    RewriteEngine on
    RewriteOptions inherit
    #Logs
    ErrorLog ${APACHE_LOG_DIR}/scott_error.log
    CustomLog ${APACHE_LOG_DIR}/scott_access.log combined

    # Block .svn, .git
    RewriteRule \.(svn|git)(/)?$ - [F]

    # Recommended: XSS protection
    <IfModule mod_headers.c>
        Header set X-XSS-Protection "1; mode=block"
        Header always append X-Frame-Options SAMEORIGIN
    </IfModule>
</VirtualHost>





~~~~then
sudo chown -R www-data:www-data /var/www/qcg
sudo chmod -R 755 /var/www/qcg



CREATE DATABASE qcg CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;


GRANT ALL PRIVILEGES ON qcg.* TO 'wordpress'@'locahost';



<VirtualHost *:80>
    # The primary domain for this host
    ServerName scottsreview.com

    DocumentRoot /var/www/scottsreview
    <Directory /var/www/scottsreview>
        Require all granted
        # Allow local .htaccess to override Apache configuration settings
        AllowOverride all
    </Directory>
    # Enable RewriteEngine
    RewriteEngine on
    RewriteOptions inherit

    # Block .svn, .git
    RewriteRule \.(svn|git)(/)?$ - [F]

    # Recommended: XSS protection
    <IfModule mod_headers.c>
        Header set X-XSS-Protection "1; mode=block"
        Header always append X-Frame-Options SAMEORIGIN
    </IfModule>
</VirtualHost>
