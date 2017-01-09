# v0.4.x
As part of the version 0.4.x series, we completely overhauled our API to handle smarter and better course map generation. The basic summary API has been overhauled with something like this
```
  {
    "courseAOS": [
      {
        "aosName": "Master of Business Law",
        "code": "B6013-0"
      }
    ],
    "courseCode": "B6013",
    "courseName": "Bachelor of Business Law (double)",
    "managingFaculty": "Faculty of Business and Economics"
  }
```

That way when searching, you start off searching the courseName then you search for your area of study, simple right?