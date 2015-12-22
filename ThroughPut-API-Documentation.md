ThroughPut 

      URL  :  getThroughPut

      Method: GET

       Query : startTime , endTime ,interval 

                     startTime - should be number in milliseconds

                     endTime - should be number in milliseconds

 
                     interval - hour, day , week ,month ( all are string)

   INPUT should be like this 

                https://mlb-portal.cisuw.com/getThroughPut?startTime=12345&endTime=5678&interval=hour

Response would be
 
 
for a hour 

      {"rxData":[{"throughPutData":175.52}],"txData":[{"throughPutData":340}]}
for a day 
      
{  
   "rxData":[  
      {  
         "throughPutData":175.52
      },
      {  
         "throughPutData":23
      },
      {  
         "throughPutData":56
      },
      {  
         "throughPutData":67
      }
   ],
   "txData":[  
      {  
         "throughPutData":72
      },
      {  
         "throughPutData":33
      },
      {  
         "throughPutData":89
      },
      {  
         "throughPutData":44
      }
   ]
}

for a week 

{  
   "rxData":[  
      {  
         "throughPutData":175.52
      },
      {  
         "throughPutData":12
      },
      {  
         "throughPutData":45
      },
      {  
         "throughPutData":67
      },
      {  
         "throughPutData":89
      },
      {  
         "throughPutData":66
      },
      {  
         "throughPutData":14
      }
   ],
   "txData":[  
      {  
         "throughPutData":35
      },
      {  
         "throughPutData":34
      },
      {  
         "throughPutData":56
      },
      {  
         "throughPutData":78
      },
      {  
         "throughPutData":09
      },
      {  
         "throughPutData":23
      },
      {  
         "throughPutData":83
      }
   ]
}

for a month

{  
   "rxData":[  
      {  
         "throughPutData":175.52
      },
      {  
         "throughPutData":12
      },
      {  
         "throughPutData":45
      },
      {  
         "throughPutData":67
      },
      {  
         "throughPutData":89
      }
   ],
   "txData":[  
      {  
         "throughPutData":35
      },
      {  
         "throughPutData":34
      },
      {  
         "throughPutData":56
      },
      {  
         "throughPutData":78
      },
      {  
         "throughPutData":09
      }
   ]
}