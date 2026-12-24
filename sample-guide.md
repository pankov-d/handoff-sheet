Northwind Studio

# Sales team handoff

Workflows 2   ·   Steps 10   ·   Accounts 3   ·   Disabled steps skipped 0

Test with a sample lead in the training sheet. Leave it unassigned, run the daily follow-up manually and check that it appears once in the test channel.

## Connect each account

- [ ] **Google Sheets OAuth2 · 1 / Sales operations**  
  1. Lead intake / Log lead \#2 · 1. Lead intake / Update status \#5 · 2. Daily follow-up / Check unassigned leads \#2
- [ ] **Slack · 1 / Team lead**  
  1. Lead intake / Alert sales \#4 · 2. Daily follow-up / Post daily digest \#4
- [ ] **Gmail OAuth2 · 1 / Sales operations**  
  1. Lead intake / Send welcome \#6

## Review the setup

- [ ] **Check the production URL and access settings.**  
  1. Lead intake / Lead form \#1
- [ ] **Confirm timezone and run schedule.**  
  2. Daily follow-up / Every weekday \#1

## Run a test

- [ ] **Use a test destination and synthetic input.**  
  Keep live triggers off. Check for steps that send messages or change records.
- [ ] **Test · Lead intake**  
  1. Lead intake / Lead form \#1 Check each branch and verify the result in the destination.
- [ ] **Test · Daily follow-up**  
  2. Daily follow-up / Every weekday \#1 Check each branch and verify the result in the destination.
- [ ] **Agree on who handles failures.**  
  Verify alert delivery. Get approval before enabling live runs.

Numbers refer to positions in the JSON file. Verify access and settings in n8n.