## UML Diagram
![UML Diagram](https://lh4.googleusercontent.com/A3gqeDEub-aEY_uB5uzE06cKuENXUsy4e8oYNd8h0PKWWQ84miqwZR-oTGJIX8BVlTvqUX6rTCv8JQ=w1366-h662-rw)

This is the UML diagram for the entire system:
* The User roles have been described using generalization because all the three users have common attributes
* Tourist and Guide relations with bookings and reviews are shown using composition because if guide gets deleted or if tourist gets deleted, there is no point of keeping their bookings or reviews (given or received)
* An admin can add more admins therefore it is shown using self reference
* Reviews can be given by tourist to guide or vice versa therefore an enumeration data type ```Role``` has been used
* Tourist and City has many to many relationship which has been reified to one to many relationship


***


## Admin Sequence Diagram
![Admin Sequence Diagram](https://lh4.googleusercontent.com/W2oERC9xLSxjHmyDO__8PqdARVI04Kor_MbDYsm6tMwaBuMdr8xtl8wgSLOihVJuHhyTqreVuv7xnw=w1366-h662-rw)

## Tourist & System-API Sequence Diagram
![Tourist Sequence Diagram](https://lh4.googleusercontent.com/EXXnndwHzgQKHlPVuT6MwXtbTopRoMYEJ9h39hNV62jTReicBcdIzv-PcJwYP00uGBl1h50HDHy9cg=w1366-h662-rw)

## Guide Sequence Diagram
![Guide Sequence Diagram](https://lh3.googleusercontent.com/VvcyrF_Ri2f_U1otVmK-iqcdmrB_Z6LbEpz87AsZhPo2ygyho1pWrLC5YfM0eaFAf_QjUM5IiMXg6w=w1366-h662-rw)

## Domain Objects and Users (Overall) Sequence Diagram
![Over all Sequence Diagram](https://lh4.googleusercontent.com/oShCiMD9YwxdFCdoIJL7QomLYo3c1SyiF-OrVyjXEgoMpV7_kPWMwifxjwLpZCudInAuZrgWL1NRyQ=w1366-h662-rw)
