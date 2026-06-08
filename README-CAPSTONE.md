#Company Name: PureVibe Wellness

#App Description: 

#-- Users can register/log in and create their profile. They can look for a healthy diet plan for themselves and their family members. Users can also learn about fitness exercises they can do at home, such as yoga or stretching.


#Setup Instructions:
#Step 1: Go to the GitHub frontend or backend page and click on the green <> Code tab.


#Step 2: Download ZIP file (Windows) or gh repo clone d33p-007/frontend (Linux)


#Step 3: Copy the content files to your repo
cp -r terraform/ ~/cis-410-cybersecurity-automation/


#Step 4: Set your Project ID
cd ~/cis-410-cybersecurity-automation/terraform/week6
cp terraform.tfvars.example terraform.tfvars
# Edit terraform.tfvars — replace cis410-yourname-xxxx with your actual Project ID


#Step 5: Run the workflow and make sure you are on the terraform directory. Use the cd command to get to the terraform directory to make it work before running the workflow.

terraform init
terraform plan    # should show: 2 to add
terraform apply   # type yes
terraform destroy # type yes
terraform apply   # recreate — Destroy and Rebuild principle


#Step 6: Add .gitignore file to ignore the files or folders to GitHub.

.terraform/
*.tfvars
*.tfstate
*.tfstate.backup


#Step 7: Commit files to GitHub (DO NOT commit the tfvars or tfstate files)
git add terraform/app/main.tf
git add terraform/app/variables.tf
git add terraform/app/outputs.tf
git add terraform/app/.terraform.lock.hcl
git commit -m "Week 1: GCS buckets — tfstate + logs"
git push origin main



#Team Roles:

#-- Project Lead - Pawan Mehra
#  GitHub Username: d33p-007

#-- Backend Engineer - Tre Crowley
#  GitHub Username: trecrowley

#-- Frontend Engineer - Ruweda Hassan
#  GitHub Username: Ruru489

#-- DevSecOps Engineer - Seth Richardson
#  GitHub Username: Srichardson00

#-- Security Reviewer - Wesley Ngem (me)
#  GitHub Username: cyberwes69