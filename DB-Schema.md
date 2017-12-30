CREATE TABLE users (
ROWID INTEGER NOT NULL,
email text NOT NULL,
first_name text NOT NULL,
last_name text NOT NULL,
password text NOT NULL
);

CREATE TABLE auth_tokens (
api_user INTEGER NOT NULL,
api_key text NOT NULL,
FOREIGN KEY(api_user) REFERENCES users(ROWID)
);


CREATE TABLE records (
user_id INTEGER NOT NULL,
age INTEGER,
height INTEGER,
weight INTEGER,
cholesterol INTEGER,
blood_pressure INTEGER,
FOREIGN KEY(user_id) REFERENCES users(ROWID)
);
