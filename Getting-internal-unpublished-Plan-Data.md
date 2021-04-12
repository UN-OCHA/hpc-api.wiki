# Getting internal un-published Plan Data (Caseloads, Indicators & Measurements, etc...)

This guide is for retreiving information relating to plans that may or may not yet be published. This will only work for users that have access permissions that allow them to view this data (such as Operation or Cluster leads for a particular plan).

If you are interested in retreiving published caseload and indicator data, please see the guide [Getting Caseload & Indicator Data](Getting-Caseload-&-Indicator-Data).

## Caveats

The API endpoints presented here are currently the `v2` endpoints,
which are optimized for data-entry applications like RPM,
rather than for consumption by external API users.
As a result, they do not currently provide this data in an efficient manner.

This is something that we're in the process of addressing in the design and
development of the next version of the HPC API, which you can read more about
under the section [Upcoming Changes to the API](#upcoming-changes-to-the-api).

This document will be updated once it's possible to retrieve this data using the
new API.

If you would like to be notified once this is possible, please see the section
[Keeping Up-To-Date](#keeping-up-to-date) below.

## Authentication

For all the endpoints used in this guide,
you will need to authenticate as an HID user, using a Bearer token.

More detailed guidance on how to do this will be provided at a later date,
but for now you can use the `/jsonwebtoken` endpoint with the production
server, detailed at <https://api.humanitarian.id/docs/#/>.

## Data Structure 

There are a few key data entity types made available in the API endpoints
presented in this document that it's important to be able to make sense of
to correctly join all the data together.

* ### Plan

  E.g. a single Humanitarian Response Plan that is in the HPC.tools system.

  We expect that most people following this guide will be working with respect
  to a specific plan.

* ### Governing Entity

  A Cluster or Sector within a plan.

  These are usually also aligned with a global cluster
  (which are shared across all plans in HPC.tools),
  allowing for aggregated analyses to be produced across multiple plans.

* ### Plan Entity

  These are entities that help structure the log-frame in a useful way for
  data organization and data-entry.

  Usually one of the following:

  * A Humanitarian Condition for a Plan
  * A Strategic Objective for a Plan
  * A Specific Objective for a Plan, usually aligned with a Strategic Objective
  * A Sector Objective for a Governing Entity
  * A Sector Activity for a Governing Entity

  Exactly what entities are made available via these endpoints,
  and how they relate to one another,
  depends on the internal configuration of a plan.

* ### Attachment

  An attachment is a bit of data that can be associated with either:

  * A plan
  * A Governing Entity
  * A Plan Entity

  There are a number of different types of attachments, including:

  * **Cost attachments**
  
    (which may or may not be used to calculate the plan's requirements,
    depending on the costing configuration of the plan)
  * **Caseloads**
    * Metrics relating to people, such as:
      * Total population
      * People affected
      * People in need
      * People targeted by plan
      * etc...
    * May or may not include a disaggregation,
      breaking down high-level metrics into locations and demographics.
  * **Indicators**
    * More general than caseloads, and can be used to track many other things.
      For examples of the sort of things that are tracked,
      visit the [Indicator Registry](https://ir.hpc.tools/).
  * *others (TODO)...*
* ### Monitoring Period

  A period of time for which certain metrics
  (i.e. caseloads and indicators that have been specified as **attachments**)
  should be measured for a particular plan.

  Exactly how many monitoring periods there are for a plan,
  and which attachments need to be measured,
  depends on the configuration of the plan in RPM.

  For example, it's common for plans to have 12 (monthly) periods,
  or 4 (quarterly) periods.

* ### Measurement

  A measurement is a bit of data that includes measurement metrics for a
  specific attachment in a specific monitoring period.

  Each attachment that needs to be monitored will have an associated measurement
  entity for each of the monitoring periods that have been "opened" in a plan.

  If the attachment includes disaggregated data,
  then the measurement may also include data disaggregated in the same way.









