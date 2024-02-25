
| GET                         	| /categories_with_iq                            	|
|-----------------------------	|------------------------------------------------	|
| Description                 	| Get all categories with the IQ of current User 	|
| Result Type                 	| JSON                                           	|
| Authentification mandatory? 	| Yes                                            	|
| Controller                  	|                                                	|
| Paramètres                  	| -                                              	|
| Cas d'échec                 	| User is not authentificated - 401              	|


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
| Cas d'échec                 	| User is not authentificated - 401                              	|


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

