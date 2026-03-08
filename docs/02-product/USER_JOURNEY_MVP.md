# User Journey MVP

## Journey Objective

Deliver a minimal, predictable path from interest to deployed personal site.

## End-to-End Flow

1. **Visit website**
   - User lands on the public site and navigates to the generator flow.

2. **Connect GitHub**
   - User authorizes GitHub.
   - Platform verifies account identity and repository access scope.

3. **Select repositories**
   - User chooses which repositories should inform project highlights.

4. **Choose style**
   - User selects one style variant from available template styles.

5. **Connect Vercel**
   - User authorizes Vercel for project creation/deployment.

6. **Generate website**
   - Platform creates repository in user GitHub account from template.
   - Platform triggers deployment on user Vercel account.

7. **Receive repo and deployment URL**
   - User gets final status page with:
     - generation status
     - repository URL
     - deployment URL
     - documentation link for self-managed continuation

## Post-Generation Behavior

If user returns later, they can view:

- generation status
- repository URL
- deployment URL
- continuation documentation

No editing, redeploy, or management controls are exposed in MVP.
