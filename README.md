# Ansible-Role-Tomcat-Deployment
# Multiple yml files called inside main.yml file

Execute below steps on Ansible controller machine

 Steps

# Create tomcat role
 ansible-galaxy init tomcat

# Execute role for tomcat deployment
 ansible-playbook playbookRoles.yml --extra-vars action=install 
