import subprocess

try:
    result = subprocess.run(["ansible", "--version"], capture_output=True, text=True)

    if result.returncode == 0:
        print("Ansible is installed")
        print(result.stdout)
    else:
        print("Ansible is not installed")

except FileNotFoundError:
    print("Ansible is not installed on this server")
