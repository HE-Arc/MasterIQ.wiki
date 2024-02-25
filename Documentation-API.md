
| GET                         	| /categories_with_iq                            	|
|-----------------------------	|------------------------------------------------	|
| Description                 	| Get all categories with the IQ of current User 	|
| Result Type                 	| JSON                                           	|
| Authentification mandatory? 	| Yes                                            	|
| Controller                  	|                                                	|
| Parameters               	| -                                              	|
| Failure cases               	| User is not authentificated - 401              	|

Sucess response exemple:  
{  
1:  {  
    "category":"animals",  
    "user_iq":"107",  
    },  
2:  {  
    "category":"movies",  
    "user_iq":"96",  
    },  
...  
}  

| GET                         	| /global_leaderboard                 	|
|-----------------------------	|-------------------------------------	|
| Description                 	| Get the 10 global best best players 	|
| Result Type                 	| JSON                                	|
| Authentification mandatory? 	| Yes                                 	|
| Controller                  	|                                     	|
| Paramètres                  	| -                                   	|
| Cas d'échec                 	| User is not authentificated - 401   	|


| GET                         	| /global_user_position                                     	|
|-----------------------------	|-----------------------------------------------------------	|
| Description                 	| Get the position in leaderboard and score of current user 	|
| Result Type                 	| JSON                                                      	|
| Authentification mandatory? 	| Yes                                                       	|
| Controller                  	|                                                           	|
| Paramètres                  	| -                                                         	|
| Cas d'échec                 	| User is not authentificated - 401                         	|


| POST                        	| /question/{category_id}                                        	|
|-----------------------------	|----------------------------------------------------------------	|
| Description                 	| Set the current question for the user, and return the question 	|
| Result Type                 	| JSON                                                           	|
| Authentification mandatory? 	| Yes                                                            	|
| Controller                  	|                                                                	|
| Paramètres                  	| category_id: ID of the question's category                     	|
| Cas d'échec                 	| User is not authentificated - 401 Category does not exist - 404                            	|


| GET                         	| /question/options                               	|
|-----------------------------	|-------------------------------------------------	|
| Description                 	| Get the options for the user's current question 	|
| Result Type                 	| JSON                                            	|
| Authentification mandatory? 	| Yes                                             	|
| Controller                  	|                                                 	|
| Paramètres                  	| -                                               	|
| Cas d'échec                 	| User is not authentificated - 401               	|



| POST                        	| /question                                	|
|-----------------------------	|------------------------------------------	|
| Description                 	| add a question to the community category 	|
| Result Type                 	| JSON                                   	|
| Authentification mandatory? 	| Yes                                      	|
| Controller                  	|                                          	|
| Paramètres                  	| -                                        	|
| Cas d'échec                 	| User is not authentificated - 401        	|


| POST                        	| /question/answer/option                                             	|
|-----------------------------	|----------------------------------------------------------------------	|
| Description                 	| Send answer to current question, as one of the proposed options      	|
| Result Type                 	| JSON                                                                 	|
| Authentification mandatory? 	| Yes                                                                  	|
| Controller                  	|                                                                      	|
| Paramètres                  	| -                                                                    	|
| Cas d'échec                 	| User is not authentificated - 401 User did not ask for options - 403 	|

| POST                        	| /question/answer/text                                                 	|
|-----------------------------	|------------------------------------------------------------------------	|
| Description                 	| Send answer to current question, as text                               	|
| Result Type                 	| JSON                                                                   	|
| Authentification mandatory? 	| Yes                                                                    	|
| Controller                  	|                                                                        	|
| Paramètres                  	| -                                                                      	|
| Cas d'échec                 	| User is not authentificated - 401 User already asked for options - 403 	|

| GET                         	| /leaderboard/{category_id}                                      	|
|-----------------------------	|-----------------------------------------------------------------	|
| Description                 	| Get best players in category                                    	|
| Result Type                 	| JSON                                                            	|
| Authentification mandatory? 	| Yes                                                             	|
| Controller                  	|                                                                 	|
| Paramètres                  	| -                                                               	|
| Cas d'échec                 	| User is not authentificated - 401 Category does not exist - 404 	|

| GET                         	| /user_position/{category_id}                                    	|
|-----------------------------	|-----------------------------------------------------------------	|
| Description                 	| Get user rank and IQ in category                                	|
| Result Type                 	| JSON                                                            	|
| Authentification mandatory? 	| Yes                                                             	|
| Controller                  	|                                                                 	|
| Paramètres                  	| -                                                               	|
| Cas d'échec                 	| User is not authentificated - 401 Category does not exist - 404 	|

| GET                         	| /user_iq/{category_id}                                          	|
|-----------------------------	|-----------------------------------------------------------------	|
| Description                 	| Get user IQ in category                                         	|
| Result Type                 	| JSON                                                            	|
| Authentification mandatory? 	| Yes                                                             	|
| Controller                  	|                                                                 	|
| Paramètres                  	| -                                                               	|
| Cas d'échec                 	| User is not authentificated - 401 Category does not exist - 404 	|

| POST                        	| /login                          	|
|-----------------------------	|---------------------------------	|
| Description                 	| Authentificate user             	|
| Result Type                 	| JSON                            	|
| Authentification mandatory? 	| No                              	|
| Controller                  	|                                 	|
| Paramètres                  	| -                               	|
| Cas d'échec                 	| Login credentials unvalid - 401 	|

| POST                        	| /register                    	|
|-----------------------------	|------------------------------	|
| Description                 	| Create new user account      	|
| Result Type                 	| JSON                         	|
| Authentification mandatory? 	| No                           	|
| Controller                  	|                              	|
| Paramètres                  	| -                            	|
| Cas d'échec                 	| Username already taken - 409 	|

