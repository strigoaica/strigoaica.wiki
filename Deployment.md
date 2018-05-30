## General
For deployment you need the following env variables defined:
  - STRIGOAICA_REMOTE_PATH
  - STRIGOAICA_REMOTE_HOST
  - STRIGOAICA_REMOTE_USER


**Pro Tip**: You can create a simple bash file and source it before you run the `deploy.sh`  
```
# ~/.strigoaica_exports_google
export STRIGOAICA_REMOTE_PATH=/data/strigoaica
export STRIGOAICA_REMOTE_USER=larry
export STRIGOAICA_REMOTE_HOST=google.com

# Run deploy
. ~/.strigoaica_exports_google && ./scripts/deploy.sh --files 
``` 

## Template Path
If you want to keep your template files also under VCS you can use the **--templates** flag of the `deploy.sh`
```
./scripts/deploy.sh --templates /home/larry/google/strigoaica-templates
```