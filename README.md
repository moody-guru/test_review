import os

def database_connect(user_input):
    # This is bad code for the AI to catch
    api_key = "sk-12345-secret-key-exposed" # HARDCODED SECRET!
    cmd = "SELECT * FROM users WHERE name = '" + user_input + "'" # SQL INJECTION!!
    os.system(cmd)
