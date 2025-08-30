This plugin adds **household- and network-based recipe sharing** to WordPress, allowing users to collaborate, share, and manage recipes privately with selected groups.

---

## Features

- **Households**
  - Users can create a household and manage membership.
  - Household owners can invite or remove members.
  - Household-level recipe sharing.

- **Networks**
  - Households can form networks (up to 10 households per network).
  - Invitations are sent via email; acceptance required.
  - Recipes can be shared across all accepted households in a network.
  - Households can be removed from networks by the network creator.

- **Recipe Access Control**
  - Recipes are either **private** (visible to author, household, and network) or **public** (visible to all).
  - Access is enforced via a robust **ACL layer**:
    - `RecipeAccessService` checks household and network membership.
    - Only accepted households gain access to network-shared recipes.

- **Backend Admin Support**
  - Custom WP Admin menus for households and networks.
  - Custom capabilities:
    - `household_owner` role for household management.
    - Optional roles for network management.
  - Admins retain full control; household owners only see relevant menus.

- **Front-End UI**
  - Dashboard for household owners to manage households and networks.
  - Invite/accept/reject workflows for network membership.
  - Recipe visibility controls for private/public sharing.

---

## Architecture

- **Custom Database Tables**
  - `wp_households` – stores household info
  - `wp_household_members` – join table for users in households
  - `wp_networks` – stores networks
  - `wp_network_households` – join table with invitation status
  - `wp_recipe_shares` – controls recipe visibility (private/public, household/network)

- **Service Layer (OOP)**
  - `HouseholdRepository` – CRUD households
  - `NetworkRepository` – CRUD networks
  - `MembershipService` – manage invitations, caps, roles
  - `RecipeAccessService` – evaluate recipe access based on household/network

- **Access Control**
  - Enforces permissions server-side for all recipes.
  - Integrates with WordPress capabilities for backend menus and admin access.

---

## Security & Best Practices

- No direct reliance on `post_status = private`; access is handled via ACL.
- Invitations are required for network membership; only accepted households gain access.
- Network size enforced in service layer (max 10 households per network).
- Roles and capabilities lock down the WP Admin to only what household owners need.

---

## Goals

- Enable **private collaboration** on recipes between family members or selected groups.
- Keep WordPress admin **simple and role-specific**.
- Provide a **scalable and secure** relational structure for households, networks, and recipe sharing.