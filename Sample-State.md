```javascript...```
{\
    entities: { \
         users: { \
           1: { \
               id: 1, \
               name: "Tony Wu", \
               email: "Knowbow@gmail.com" \
               }\
           2: { \
               id: 2, \
               name: "Kevin Wu", \
               email: "Kaywu@gmail.com" \
               }\
          }\
         events: { \
           3: { \
               id: 3, \
               eventId: 1, \
               locationId: 1, \
               hostId: 1 \
               }\
           4: { \
               id: 4, \
               eventId: 2, \
               locationId: 2, \
               hostId: 2 \
               }\
          }\
         locations: { \
           5: { \
               id: 5, \
               name: "SportRock", \
               address: "2978 stella street", \
               city: "Sterling" \
       }\
           6: { \
               id: 6, \
               name: "SportRock", \
               address: "8023 climb street", \
               city: "Alexandria" \
               }\
          }\
    ui: { \
           pick location: onclick { \
           event: join/host { \
    }\
    errors: { \
           login: "Wrong username/password" { \
           event: "Event page information can't be blank!" { \
    }\
    session: { \
           currentUserId: 1  \
    }\
}