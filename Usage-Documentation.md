# Protocols 
### Study protocol
A study protocol is defined in a JSON file. At the highest level, this file contains two attributes: the *properties* object which stores the metadata about the study; and the *modules* array which stores the individual survey/intervention tasks that will be delivered to the participants.

```
{
  "properties": {
    /* property attributes */
  },
  "modules": [
    /* module objects */
  ]
}
```
### Properties
```
{
  "properties": {
    "study_id": /* Required String */,
    "study_name": /* Required String */,
    "instructions": /* Required String */,
    "banner_url": /* Required String */,
    "support_email": /* Required String */,
    "support_url": /* Required String */,
    "ethics": /* Required String */,
    "pls":/* Required String */,
    "empty_msg": /* Required String */,
    "post_url": /* Required String */,
    "conditions": /* Required Array */,
    "cache": /* Required Boolean */
  },
  ...

```


### Modules
```
  ...
  "modules": [
    {
      "type":/* Required String */,
      "name":/* Required String */,
      "submit_txt":/* Required String */,
      "condition":/* Required String */,
      "alerts": {
        "title": /* Required String */,
        "message": /* Required String */,
        "start_offset": /* Required Integer */,
        "duration": /* Required Integer */,
        "times": /* Required Array */,
        "random": /* Required Boolean */,
        random_interval": /* Required Integer */,
        "sticky": /* Required boolean */,
        "sticky_label": /* Required String */,
        "timeout": /* Required Boolean */,
        "timeout_after": /* Required Integer */
      },
      "graph": {
        "display": /* Required Boolean */,
        "variable": /* Required String */,
        "title": /* Required String */,
        "blurb": /* Required String */,
        "type": /* Required String */,
        "max_points": /* Required Integer */
      },
      "sections":{
        [
          {
            "name": /* Required String */,
            "questions": [
                /* question objects */
            ],
            "shuffle": /* Array */
          }
        ]
      },
      "uuid": /* String */,
      "unlock_after": /* Array */,
      "shuffle": /* Boolean */
    } 
  ]
}

```

### Different Question Objects Json requests

* Instruction
* Text Input
* Date/Time
* Yes/No (boolean)
* Slider
* Multiple Choice
* Media
* Branching

1. Instruction 

```
...
    "questions": [
      {
        "id": /* Required String */,
        "type": /* Required String */,
        "text": /* Required String */,
        "required": /* Required Boolean */  
      }        
    ],
...
```
2. Text Input 

```
...
    "questions": [
      {
        "id": /* Required String */,
        "type": /* Required String */,
        "text": /* Required String */,
        "required": /* Required Boolean */,
        "subtype": /* Required String - Accepted values are ```short```, ```long```, and ```numeric``` */ 
      }         
    ],
...
```

3. Date/Time

```
...
    "questions": [
      {
        "id": /* Required String */,
        "type": /* Required String */,
        "text": /* Required String */,
        "required": /* Required Boolean */,
        "subtype": /* Required String - Accepted values are ```date``` (datepicker only), ```time``` (timepicker only), and ```datetime``` (both) */
      }          
    ],
...
```

4. Yes/No (boolean)

```
...
    "questions": [
      {
        "id": /* Required String */,
        "type": /* Required String */,
        "text": /* Required String */,
        "required": /* Required Boolean */,
        "yes_text": /* Required String */,
        "no_text" : /* Required String */    
      }      
    ],
...
```

5. Slider

```
...
    "questions": [
      {
        "id": /* Required String */,
        "type": /* Required String */,
        "text": /* Required String */,
        "required": /* Required Boolean */,
        "min": /* Required Integer */,
        "max" : /* Required Integer */,
        "hint_left": /* Required String */,
        "hint_right": /* Required String */
      }          
    ],
...
```
6. Multiple Choice

```
...
    "questions": [
      {
        "id": /* Required String */,
        "type": /* Required String */,
        "text": /* Required String */,
        "required": /* Required Boolean */,
        "radio": /* Required Boolean */,
        "modal" : /* Required Boolean */,
        "options": /* Required Array */,
        "shuffle": /* Required Boolean */
      }     
    ],
...
```

7. Media

```
...
    "questions": [
      {
        "id": /* Required String */,
        "type": /* Required String */,
        "text": /* Required String */,
        "required": /* Required Boolean */,
        "subtype": /* Required String - Accepted values are ```video```, ```audio```, and ```image``` */,
        "src" : /* Required String */,
        "thumb": /* Required String */ 
      }         
    ],
...
```

8. Branching

```
...
    "questions": [
      {
        "id": /* Required String */,
        "type": /* Required String */,
        "text": /* Required String */,
        "required": /* Required Boolean */,
        ...
        "hide_id": /* Required String */,
        "hide_value" : /* Required String/Boolean */,
        "hide_if": /* Required Boolean */ 
      }         
    ],
...
```




# Usage

## Dependencies

schema depends on the following frameworks:

* [Ionic](https://ionicframework.com/) - Cross-platform mobile app development
* [node.js](https://nodejs.org/en/) - Cross-platform JavaScript run-time environment
* [Chart.js](Chart.js) - Open source HTML5 charts

### Plugins

schema uses the following Ionic Native plugins to achieve native functionality:

| Plugin | Documentation |
| ------ | ------ |
| Barcode Scanner | [https://ionicframework.com/docs/native/barcode-scanner](https://ionicframework.com/docs/native/barcode-scanner) |
| LocalNotifications | [https://ionicframework.com/docs/native/local-notifications](https://ionicframework.com/docs/native/local-notifications) |
| SQLite | [https://ionicframework.com/docs/native/sqlite](https://ionicframework.com/docs/native/sqlite) |
| FileTransfer | [https://ionicframework.com/docs/native/file-transfer](https://ionicframework.com/docs/native/file-transfer) |
| File | [https://ionicframework.com/docs/native/file](https://ionicframework.com/docs/native/file)

## Localisation
schema uses the [ngx-translate](https://github.com/ngx-translate/core) library for translation. If you wish to contribute a localised version of the app's strings in another language, the file ```src/assets/i18n/en.json``` should be used as a template. 


