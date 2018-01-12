This page describes the current policy for contributors, committers, and technical committees (TCs) involved in creating and maintaining common goods prioritized by this community. This policy, and the overall governance of this community of practice is defined by its members and is subject to change and evolve as needed. The current policy was inspired by the [Node.js Community Contributing Guide](https://github.com/nodejs/TSC/blob/master/BasePolicies/CONTRIBUTING.md).

The goal of this document is to create a contribution process that:

* Encourages new contributions.
* Encourages contributors to remain involved.
* Avoids unnecessary processes and bureaucracy whenever possible.
* Creates a transparent decision making process which makes it clear how
contributors can be involved in decision making.

# Definitions

* A **Common Good** is a work product that can be used by any community members to advance their efforts and the goals of the CoP, including documentation (e.g., implementation guide, endorsed data standards and definitions) or open-source code libraries that can be adopted and integrated into digital platforms.

Community members will play different roles to create each common good, with the roles varying in type of input and time commitment. Every member should participate to the degree that ensures the resulting common good is valuable to their organization’s mission and advances the community's efforts.

* A **Contributor** is any individual who provides input on a common good’s requirements, raises issues, or submits updates to the code (i.e. pull requests). 

   _Time commitment: Ad-hoc participation of 2-3 hours per month._

* A **Committer** is an individual who has been given access to edit a common good (e.g., has write access to the GitHub repository where the code is hosted). 

   _Time commitment:  Dedicated participation of 5-10 hours per month._

* A **Technical Committee (TC)** is a group of committers representing the required technical and subject matter expertise to create, manage the development of, and maintain a common good. 

   _Time commitment:  Substantial participation of 20-40+ per month._

# Logging Issues

Log an issue for any question or problem you might have. When in doubt, log an issue, 
any additional policies about what to include will be provided in the responses. The only
exception is security disclosures which should be sent privately.

Committers may direct you to another repository, ask for additional clarifications, and
add appropriate metadata before the issue is addressed.

# Contributions

Any change to resources in this repository must be through pull requests. This applies to all changes
to documentation, code, binary files, etc. Even long term committers and TC members must use
pull requests.

No pull request can be merged without being reviewed.

For non-trivial contributions, pull requests should sit for at least 36 hours to ensure that
contributors in other timezones have time to review. Consideration should also be given to 
weekends and other holiday periods to ensure active committers all have reasonable time to 
become involved in the discussion and review process if they wish.

The default for each contribution is that it is accepted once no committer has an objection.
During review committers may also request that a specific contributor who is most versed in a 
particular area gives a "looks good to me (LGTM)" before the pull request can be merged. There is no additional "sign off" 
process for contributions to land. Once all issues brought by committers are addressed it can 
be landed by any committer.

In the case of an objection being raised in a pull request by another committer, all involved 
committers should seek to arrive at a consensus by way of addressing concerns being expressed 
by discussion, compromise on the proposed change, or withdrawal of the proposed change.

If a contribution is controversial and committers cannot agree about how to get it to land
or if it should land then it should be escalated to the TC. TC members should regularly
discuss pending contributions in order to find a resolution. It is expected that only a 
small minority of issues be brought to the TC for resolution and that discussion and 
compromise among committers be the default resolution mechanism.

# Becoming a Committer

All contributors who land a non-trivial contribution should be on-boarded in a timely manner,
and added as a committer, and be given write access to the repository.

Committers are expected to follow this policy and continue to send pull requests, go through
proper review, and have other committers merge their pull requests.

# TC Process

The TC uses a "consensus seeking" process for issues that are escalated to the TC. 
The group tries to find a resolution that has no open objections among TC members.
If a consensus cannot be reached that has no objections then a majority wins vote
is called. It is also expected that the majority of decisions made by the TC are via 
a consensus seeking process and that voting is only used as a last-resort.

Resolution may involve returning the issue to committers with suggestions on how to 
move forward towards a consensus. It is not expected that a meeting of the TC 
will resolve all issues on its agenda during that meeting and may prefer to continue
the discussion happening among the committers.