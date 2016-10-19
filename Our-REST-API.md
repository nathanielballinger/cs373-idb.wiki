**NOTE: Our team is hard at work to bring the [RESTful API](http://searchcloudstorage.techtarget.com/definition/RESTful-API) to life. Stay tuned!**

Our goal at Team KANCE is to provide you will all of the information that you desire how you want it and as efficiently as possible. In order to do this, we are building a RESTful API for you, the client. Via an [HTTP](https://en.wikipedia.org/wiki/Hypertext_Transfer_Protocol) GET request, you can receive a [JSON](http://www.json.org/) object containing all of the data that pertains to your favorite character, game, or platform. We are in the beginning stages of designing this API but here is a json example that you can expect in the future:
    
    `[
            {
                "name": "Sonic Adventure 2 Battle",
                "release_date": "6-15-1994,
                "characters": [
                    {
                        "name": "Sonic the hedgehog",
                        "gender": "male"
                    }, {
                        "name": "Amy Rose",
                        "gender": "female"
                    }, {
                        "name": "Myles Tails Prower",
                        "gender": "male"
                    
                    }
                ],
                "platforms": [
                    {
                        "name": "nintendo gamecube",
                        "abbreviation": "GBA",
                        "original release price": 250
                    }
                ]
                
            }
        ]`

We will be documenting our API using [Apiary](https://apiary.io/)