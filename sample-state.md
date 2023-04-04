```
{  
entities: {  
  users: {  
    1: {  
      id: 1,  
      email: 'mira@gmail.com',  
	}  
    2: {  
      id: 2,  
      email: 'tolik@gmail.com' 	
    }  
  },  


  listings: {  
    1: {  
      id: 1,  
      userId: 1, 
      city: 'Paris',
      country: 'France',
      price: 100, 
      images: 'images/listings/1',  
      description: "Sunny apartment"   
    },  
    2: {  
      id: 2,  
      userId: 1, 
      city: 'Provance',
      country: 'France',
      price: 80, 
      images: 'images/listings/2',  
      description: "Quiet and cozy" 
    },  
    3: { 
      id: 3,  
      userId: 2, 
      city: 'Moscow',
      country: 'Russia',
      price: 80, 
      images: 'images/listings/3',  
      description: "Close to the Red Square"   
    },  
  },  


  trips: {  
    1: {  
      id: 1,  
      travelerId: 2,  
      listingId: 1,  
      startDate: 05-01-2023,  
      endDate: 05-14-2023  
     },  
  },  


  reviews: {  
    1: {  
      id: 1,  
      reviewerId: 2,  
      listingId: 1,  
      body: 'The best city in the world! Great value/price combo',  
      rating: 4  
    },  
  },  


  ui: {  
    loading: true/false,  
    modal: true/false  
  },  


  errors: {  
    login: ["Incorrect username or password"],  
    listingForm: ["Description cannot be blank", 
                  "Price cannot be blank", 
                  "City cannot be blank", 
                  "Country cannot be blank", 
                  "Price cannot be blank",
                  "Add images"],
    reviewForm:  ["Rating cannot be blank",
                  "Body cannot be blank"]
  },  


  session: { currentUserId: 1 }  
}
```