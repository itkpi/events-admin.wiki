Reset password
===================

    psql -h 127.0.0.1 -p 5433 admindb luke
    update users set password='cb33747aa0d62a285e2fad457942882d00e81952' where username='username'

sets password 12345678 for user <username>