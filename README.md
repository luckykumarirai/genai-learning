## Intsall UV 
1. powershell -c "irm https://astral.sh/uv/install.ps1 | iex"
2. Add uv to your PATH by command or manually by editing env variable

## to create a new project 
1. mkdir firstUVProject
2. cd firstUVProject
3. uv init
4. uv venv
5. uv add <packagesname> - list all packages in requirement.txt run commnad uv add -r requirement.txt
6. uv run main.py - to run project 

## to add jupiter notebook
1. uv add notebook
2. creat a file.ipynb inside project
3. jupyter notebook


