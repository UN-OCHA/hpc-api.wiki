The HPC Response Monitoring API is analytical tools designed to leverage HPC data and can be customized to suit various contexts. it includes for each plan the following datasets:

* **Plan Clusters** : includes all clusters activated which has caseloads and financial requirements.

* **Organizations**: Includes the organizations involved with the plan. Organizations can be the partners submitting projects, partners receiving funds and donors sending funds.
* **locations**: Includes all updates CODs at all Admin levels of the plan 

* **Caseloads** are metrics relating to populations, such as:
  * Total population
  * People affected
  * People in need
  * People targeted by plan

in addition to their measurements such as reached population, cumulative reached populations...etc.

* **Indicators** are more general, and can be used to track progress. data captured for indicators are the indicators descriptions, metrics such as Indicator target, and their measurements such as Indicator measure.

* **financial Data**: included all financial requirements and funding details related to plan, such as  
  *Requirements: broken down by Plan cluster, global cluster (with Many-to-Many relationship with the Plan Cluster), and  by organization. the breakdown by organization can be empty if the plan has no projects.
  *Funding: broken down by Plan cluster, global cluster (with Many-to-Many relationship with the Plan Cluster), and  by receiving organization and by donor.

## Getting Started using the Response Monitoring Tool API
* [Using the API Directly](#using-the-api-directly)
* [Using the Excel Workbook](#using-the-excel-workbook)
* Using our Dashboard Tool. 

## Using the API Directly

### Request

API requests should be `GET` requests to the following URL.

```
https://api.hpc.tools/v2/plan/[planId]/responseMonitoring
```

With the following query parameters:

| Parameter          | Required / Default Value | Details                       |
| ------------------ | ------------------------ | ----------------------------- |
| `planId`           | **Required**             | The numeric ID of the plan you wish to get data for. |
| `includeCaseloadDisaggregation` | **Optional** (default: `false`) | Set to `false` if caseload disaggregated data should be included |
| `includeIndicatorDisaggregation`   | **Optional** (default: `false`) | Set to `false` if indicators disaggregated should be included |
| `disaggregationOnlyTotal`  | **Optional** (default: `true`) | Set to `true` if per-project budget breakdowns should be included |

For example, requests could look like the following:

* ```
  GET https://api.hpc.tools/v2/plan/1174/responseMonitoring
  ```
* ```
  GET https://blue.dev.api-hpc-tools.ahconu.org/v2/plan/1174/responseMonitoring?includeCaseloadDisaggregation=true&includeIndicatorDisaggregation=true&includeTotal=true
  ```


