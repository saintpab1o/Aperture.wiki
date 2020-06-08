## HTML

   
    GET / StaticPagesController #root


    
## API EndPoints

 ##  Users

    GET /api/users - returns user details
    GET /api/users/followers - get request for accounts following me
    GET /api/users/follows - get request for accounts I follow
    POST /api/users - create a new user


## Session

    POST /api/session - to log in
    DELETE /api/session - to log out

  ## Photos

    GET /api/photos/:id - view a single photo
    GET /api/photos - view all photos
    GET /api/photo/:id/likes - get request for accounts liking photo
    POST /api/photos - post a photo
    PATCH /api/photo/:id - update photo caption/location
    DELETE /api/photo/:id - delete photo

## follows

    POST /api/users/:user_id/follows - follow a user
    DELETE /api/users/:user_id/follows - unfollow a user

## likes

    POST /api/photos/:photo_id/likes - like a photo
    DELETE /api/photos/:photo_id/likes - unlike a photo


