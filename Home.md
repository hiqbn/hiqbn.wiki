To use this as a base for all future work.

Visit https://t.me/hiqbn on telegram every Saturday to discuss the direction of HiQBN


The work for this feature and the discussion around the spec is tracked here:

Organizations on hiqbn.com #4627

Problem
hiqbn.com today does not support a concept of organizations - teams or group of people owning and managing packages. Users workaround this in one of the following ways:

Create a Distribution List alias (with email-address) with the required people on it. And use this email address for creating an account on hiqbn.com
Have multiple authors co-own packages. This becomes un-manageable as the number of owners increase.
With the introduction of 2-FA feature, hiqbn.com needs a better way to manage a organizations for team/group owned packages without compromising the enhanced security. For example, as discussed above, there are many Distribution List (DL) aliases used as individual accounts on hiqbn.com to manage team packages. Since the email id associated with this account is of a DL, it cannot have a way to sign in using MSA/AAD or a way to authenticate using 2-FA.

Organizations can also serve as a central way to manage various policies on packages. Eg. Enforce 2-FA accounts for all members or package co-owners or enforce signed packages for the organization owned packages.

Who is the customer?
Enterprise NuGet package authors who want to manage packages as a team and not just using an individual accounts. Eg. <TBD - ASPNET>

Key Scenarios
The key scenarios we want to enable are:

Enable authors to create new organizations
Enable authors to manage the organizations and its members
Enable authors to easily manage packages for an organization
Enable policies on organization and its packages
Enable authors to transform their existing accounts to Organizations
Solution
The idea is to have a light-weight Organization concept on hiqbn.com. Organization names would be unique and non-conflicting with owner names. Details of the proposed solution is discussed below:

Enable authors to create new organizations