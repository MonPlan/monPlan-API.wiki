# monPlan API v0.7.0 and Newer
Unlike our original API (https://github.com/MonashUnitPlanner/monPlan-API), this is the API Server built with Java and is used by monPlanR for server side logic. As well as using Google's GAE Datastore instead of a local instance of mongoDB.

To use this API go to https://monplan-api-dev.appspot.com/


API Version: `v0.7.0-preview`

This original project has now **depreciated** as we are moving to a Java Environment for interaction with _Google App Engine's Datastore_

# To Do
* [x] Implement CORS into Header to allow for cross origin requests   (`Access-Control-Allow-Origin → *`)

## Basic
* [x] Common Teaching Periods

## Units
* [x] Basic Unit Info
* [x] Unit Info based off Unit Rules
* [X] Unit Rules

## Courses
* [x] Loading Course maps (`WARNING: We have restructured on how to call this`)
* [x] Course Maps
* [x] Course Info based off Course ID

## Snapshots
* [ ] Gettings snapshots based off entity's `id`
* [ ] Inserting new snapshot based off body of **POST** request



---




# Usage
The tables below will update periodically once a API call is available




## Instructions

### General Requests

| **Type** | **Instruction**            | **Storage Type**    | **Intro (Current)** | **Returns** | **Example Return** |
|---|------------------------|-----------------|-----------------|------| -------|
| GET | /basic/units         | Google Datastore       | v0.7.0   `New!`         | Returns basic type maps, based off (types), types include: units, teachingperiods, etc. | ``` { unitCode:  %%%####, unitName: "...", faculty: "..." }```               
| GET | /basic/periods | Google Datastore | v0.7.0 `New!` | Returns common teaching periods information | ```[..., {id: ###.., ,"name":"...","code":"%#-##","startDate":"YYYY-MM-DD","endDate":"YYYY-MM-DD"}, ...]```
| GET | /basic/courses | Google Datastore | v0.7.0 `New!`  | Returns all the course maps availiable, once you have a courseCode, you can then perform a courseMap search | ```[..., { "id":"#####","aosCode":"L3002-4","aosName":"Materials Engineering specialisation","courseCode":"L3002","courseName":"Bachelor of  Laws and Engineering (double)","managingFaculty":"Faculty of Law"}, ...]``` | 
| GET | /basic/courses/{courseCode} | Google Datastore | v0.7.0 `New!` | Returns all the course maps availiable that have a matching course code | ```[..., { "id":"#####","aosCode":"L3002-4","aosName":"Materials Engineering specialisation","courseCode":"L3002","courseName":"Bachelor of  Laws and Engineering (double)","managingFaculty":"Faculty of Law"}, ...]``` | 

### Unit Calls
| T | Instruction            | Storage Type    | Intro (Current) | Returns  |
|---|------------------------|-----------------|-----------------|-------------------------------------------------------------------------------------------------------------------------|
| G | /units/(unitCode)      | Datastore | v0.1 (v0.7.0 `New!` )     | Returns everything about the course about the course including unit rules                                                       

Example Return

```
{
  "preqs": "VCE Mathematics Methods or Specialist Mathematics units 3 & 4 with a study score of 25 or MTH1010.Note: For 2016 Further Mathematics with a study score of 35 will be accepted.",
  "creditPoints": 6,
  "rules": [
    {
      "startDate": "1/01/2017",
      "status": "ACTIVE",
      "ruleSummary": "INCOMP-IW",
      "ruleString": "Incompatible with achievement in (I/W) {FIT1029}",
      "endDate": ""
    },
    {
      "startDate": "1/01/2016",
      "status": "ACTIVE",
      "ruleSummary": "INCOMP-IW",
      "ruleString": "Incompatible with achievement in (I/W) {FIT1029}",
      "endDate": "31/12/2016"
    }
  ],
  "locationAndTime": "...",
  "enjoyScore": 3.47826087,
  "learnScore": 3.390116526,
  "learnResponse": 45,
  "proh": "FIT1029",
  "scaBand": "FIT1045",
  "unitName": "Algorithms and programming fundamentals in python",
  "enjoyResponse": 90,
  "faculty": "Faculty of Information Technology",
  "unitCode": "FIT1045",
  "eftsl": 0.125
}
```

### Course Calls
| T | Instruction            | Storage Type    | Intro (Current) | Returns  |
|---|------------------------|-----------------|-----------------|-------------------------------------------------------------------------------------------------------------------------|
| G | /courses/(code)      | Datastore | v0.1 (v0.7.0 `New!` )     | Returns descriptive (same as course/ext details about the course                                               |

### User Snapshots
| T | Instruction            | Storage Type    | Intro (Current) | Returns                                                                                                                 |
|---|------------------------|-----------------|-----------------|-------------------------------------------------------------------------------------------------------------------------|
| G | /snaps/(identifier)     | mongoDB         | v0.5.10         | **N/A use https://api2.monplan.tech/snaps/**                                                                       |
| P  | /snaps/                 | mongoDB         | v0.5.10         | **N/A use https://api2.monplan.tech/snaps/**                                                        |
