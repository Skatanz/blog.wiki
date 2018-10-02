# DB構成

### user_table
* id : inc
* mail : str
* pass : str

### kiji_table
* id : inc
* user_id
* title : str
* kiji : text
* created_at : timestamp
* updated_at : timestamp
