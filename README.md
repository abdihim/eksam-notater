# eksam-notater

bashssh brukernavn@ip-adresse          # koble til server
exit                                # logg ut
hostname -I                         # vis IP-adresse
ping ip-adresse                     # sjekk tilkobling

Flask
bashpython3 app.py                      # start Flask
ctrl + C                            # stopp Flask

MariaDB — terminal
bashsudo systemctl status mariadb       # sjekk om MariaDB kjører
sudo systemctl start mariadb        # start MariaDB
sudo systemctl restart mariadb      # restart MariaDB
sudo mysql -u root                  # logg inn som root
mysql -u brukernavn -p              # logg inn som bruker

MariaDB — inne i databasen
sqlSHOW DATABASES;                     -- vis alle databaser
USE Forum;                          -- velg database
SHOW TABLES;                        -- vis alle tabeller
DESCRIBE users;                     -- vis struktur på tabell

SELECT * FROM users;                -- hent alle brukere
SELECT * FROM users WHERE username='abdi';  -- hent spesifikk bruker
INSERT INTO users (username, password) VALUES ('abdi', '1234');  -- legg til bruker
DELETE FROM users WHERE username='abdi';    -- slett bruker

CREATE DATABASE navn;               -- lag ny database
DROP DATABASE navn;                 -- slett database

CREATE TABLE users (                -- lag ny tabell
    id INT AUTO_INCREMENT PRIMARY KEY,
    username VARCHAR(100) NOT NULL,
    password VARCHAR(255) NOT NULL
);

DROP TABLE users;                   -- slett tabell
ALTER TABLE users MODIFY password VARCHAR(255);  -- endre kolonne

SHOW GRANTS FOR 'abdi'@'%';        -- vis tilganger
GRANT ALL PRIVILEGES ON Forum.* TO 'abdi'@'%';  -- gi tilganger
FLUSH PRIVILEGES;                   -- oppdater tilganger
EXIT;                               -- logg ut

Git
bashgit init                            # initialiser git
git add .                           # legg til alle filer
git commit -m "melding"            # lagre endringer
git push                            # push til GitHub
git status                          # sjekk status
git log --oneline                   # vis historikk

Port og nettverk
bashss -tlnp | grep 5000               # sjekk at port 5000 er åpen
ss -tlnp | grep 3306               # sjekk at MariaDB port er åpen

Lage tabell med meld feil
sqlCREATE TABLE meld_feil (
    id INT AUTO_INCREMENT PRIMARY KEY,
    navn VARCHAR(100) NOT NULL,
    epost VARCHAR(100) NOT NULL,
    beskrivelse TEXT NOT NULL,
    dato TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

Lage tabell med brukere
sqlCREATE TABLE users (
    id INT AUTO_INCREMENT PRIMARY KEY,
    username VARCHAR(100) NOT NULL,
    password VARCHAR(255) NOT NULL
);
