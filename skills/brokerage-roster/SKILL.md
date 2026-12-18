---
name: brokerage-roster
description: Manage a Placester brokerage roster - list and look up agents, offices and agent groups, invite agents, update agent bios, publish or hide agent profiles, and switch to a brokerage account you manage. Use when a broker or brokerage admin asks about their agents or offices, wants to onboard or offboard an agent, or wants to organize agents into teams.
argument-hint: "[task]"
---

# Brokerage roster

Help a broker or a brokerage Admin keep the roster correct. Write actions
need the brokerage owner or an Admin of it. Anyone else gets an access
error; explain that plainly.

If the user gave arguments with the command, use them: $ARGUMENTS

## 1. Pick the account

Call `whoami` to see which account the session acts as. If the user manages
other accounts, call `list_managed_accounts`, then `switch_account` with
the `account_id` the user picks. Every later call uses that account. Call
`switch_account` with no `account_id` to go back.

## 2. Read the roster

- Agents: `list_agents` (with `search`, `page`, `per_page`) and `get_agent`.
- Offices: `list_offices` and `get_office`.
- Groups and teams: `list_bam_groups`.
- Pending invitations: `list_invitations`.
- Roles: `list_roles`. Brokerage websites: `list_brokerage_sites`.

Show results as a table. For a large roster, give counts first, then ask
what to show.

## 3. Change the roster, with confirmation

Show what will change and get a clear yes before each write:

- Invite: `invite_agent` with `agent_name` (first and last name) and
  `agent_email`, and an optional `invite_note`. The invitation is an email
  to that person. Resend with `resend_invitation`.
- Edit: `update_agent` changes the first name, last name or bio. The email
  is the agent's login; change it in Placester Admin.
- Website profile: `publish_agent` shows the agent on the brokerage
  website; `unpublish_agent` hides the profile.
- Offboard: `deactivate_agent` removes the agent's access and hides the
  profile. `restore_agent` brings it back. Do the same for offices with
  `deactivate_office` and `restore_office`.
- Groups: `create_bam_group` with `group_name` and optional `agent_ids`;
  `rename_bam_group` to rename.

For a bulk change, list every agent first, confirm once for the whole list,
then report each result. Stop and report on the first access error.

Admin access and roles are granted in Placester Admin, not here.

## Agent bios

When you write or edit an agent bio, describe the agent's experience,
services, areas served and credentials. Follow the Fair Housing Act (42
U.S.C. § 3604(c) and 24 CFR 100.75): never describe the clients the agent
wants in terms of race, color, religion, sex, handicap, familial status or
national origin. An agent can list the languages they speak.
