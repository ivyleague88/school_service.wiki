# ORBIT DASHBOARD DEPOYMENT

## 1. Tracking stats


### a. Add a new route to server config

A new route has been created in `/server/analytics` to record all figures for analytic process

In the file `server.js`, add these 2 lines

```js
// add analytics router
var analytics = require('./server/analytics/analyticsRouter');
```

and make sure the Nodejs server uses this route


```js
// update the router
app.use('/api/analytics', analytics);
```

So we will call the API at the address `/api/analytics`


When we update the new route, we will add new **Factory**


### b. Add a new factory 

We add a new factory in the file `public/app/project/projectFactory.js` called `Analytics`

```js
.factory('Analytics', ['$resource',
        function($resource) {

            return $resource('/api/analytics/:id', null, {
                'keyword': {
                    method: 'POST',
                    url: '/api/analytics/keyword'
                },
                'searchedProject': {
                    method: 'POST',
                    url: '/api/analytics/searched-project'
                },
                'visitor': {
                    method: 'POST',
                    url: '/api/analytics/visitor'
                }
            });
        }
    ]
```

- `keyword` for tracking all keywords searched by users
- `searchedProject` for tracking the number of searched projects per keyword
- `visitor` has 2 roles: tracking the number of visit per day per country and tracking the number of page views. By default, for tracking the number of visits, we only count ONE VIIST when there is any activity within 10 mins


To config the duration to count ONE visit, please change in the file `server/analytics/analyticsRouter.js`

```js
            var oneMIN = 1000 * 60;
            //10 means 10 mins
            var defaultInterval = 10;

            var lastVisitDate = user.created_at;
            var now = new Date();
```

Change the number 10 to whatever you want


### c. Update collections' schemas

For better tracking, we need to update Schema for `Projects` and `Questions` collection

#### i. Projects Collection


1.Go to the file `server/project/projectSchema.js`, add a new field

```json
updatedDate: {
        type: Date,
        default: Date.now
    }
```

2.Go to thefile `server/project/projectRouter.js`, add this lines of code

```js
router.post('/', function(req, res, next) {
    req.body.updatedDate = new Date(); // THIS IS 2 NEW LINES
    req.body.createdDate = new Date(); // THIS IS 2 NEW LINES
    Project.create(req.body, function(err, post) {
        if (err) return next(err);
        res.json(post);
    });
});
```

```js
router.put('/:id', function(req, res, next) {
    req.body.updatedDate = new Date(); // THIS IS A NEW LINE
    Project.findByIdAndUpdate(req.params.id, req.body, function(err, post) {
        if (err) return next(err);
        res.json(post);
    });
});
```

#### ii. Questions Collection

1.Add a new property to Questions in `server/questions/questionSchema.js`

```js
var ProjectSchema = new mongoose.Schema({
    content: String,
    project_id: mongoose.Schema.Types.ObjectId,
    user: mongoose.Schema.Types.Mixed,
    country: String,// THIS IS A NEW PROPERTY
    createdDate: {
        type: Date,
        default: Date.now
    }

});
```

### d. Add tracking code


**TO TRACK**:

- `1.<By User> top 10 keyword search per user`
- `4.<By country> top 10 keyword search`

First, we need to add the new defined `Analytics` factory to the function params in `SearchController` at `public/app/search/searchController.js`

```js
angular.module('project')
    .controller('SearchController', ['$scope', 'Users', '$location', '$routeParams', 'auth', 'Credentials', 'Projects', 'Analytics',
        function($scope, Users, $location, $routeParams, auth, Credentials, Projects, Analytics) {

..........
```

Then we add these new lines of code

```js
            Analytics.keyword({
                name: $routeParams.q,
                user_id: $scope.auth.profile._id,
                role: $scope.auth.profile.role,
                job_role: $scope.auth.profile.job_role,
                country: $scope.auth.profile.country
            }, function(ret) {
                console.log('analytics', ret);
            })
```


**TO TRACK**:

- `7. <By country>number of searched projects listed per category`

We perform tracking call when a user searches for a keyword for the function `Projects.search(<PARAM>,<CALLBACK>)`

```js
                // for tracking searched projects
                var pStats = {};
                for (var i = 0; i < projects.length; i++) {
                    var cat = projects[i].category;
                    if (!pStats[cat]) {
                        pStats[cat] = 1;
                    } else {
                        pStats[cat] += 1;
                    }
                };
                Analytics.searchedProject({
                    keyword: $routeParams.q,
                    user_id: $scope.auth.profile._id,
                    dat: pStats,
                    country: $scope.auth.profile.country
                }, function(ret) {
                    console.log('searched projects', ret);
                })
```

We have to add these lines of code in the beginning  of the controller

```js
            // for analytics
            // check for authentication
            $scope.auth = Credentials.auth();
            if (!$scope.auth.isAuthenticated) {
                Credentials.login();
                return;
            }
```

**TO TRACK**:

- `2. <By country> top 10 users  - based on number of visits`
- `3. <By country> number of page views per day and week`
- `6. <By country>number of visitors based on Role (Manager, Engineer, Analyst)`

We add these lines of code 

```js
            Analytics.visitor({
                user_id: $scope.auth.profile._id,
                role: $scope.auth.profile.role,
                job_role: $scope.auth.profile.job_role,
                country: $scope.auth.profile.country
            }, function(ret) {
                console.log('visitor', ret);
            });
```
The lines of code will perform tracking visits and page view as a same time

We add the code block to to all the controller we need to perform tracking

- projectController
- projectDetailController
- projectCategoryController
- projectListController
- profileController
- profileEditController
- homeController

**TO TRACK**:

- `5. <By country>number of pieces of content (including comments on projects, invitations, acceptance, change of project status to completed) per week`
- `8. <By country> number of projects completed`

To track the number of comments, we add update the function `$scope.submitQuestion = function() {...}` in `projectDetailController.js`

```js
              $scope.submitQuestion = function() {


                var newQuestion = {
                    content: $scope.question,
                    project_id: $scope.project._id,
                    user: {
                        name: $scope.auth.profile.name,
                        user_id: $scope.auth.profile.user_id,
                        picture: $scope.auth.profile.picture,
                    },
                    country: $scope.auth.profile.country // THIS IS A NEW LINE
                };
                ...........
              }
``` 

Because we have added the new `updatedDate` to `Questions` and `Projects` collections, so we will perform calculating these stats( # of invitation, # of acceptance ... ) based on the `updatedDate` field

## 2. Admin dashboard

The demo URL http://52.11.98.123/dashboard


The dashboard uses the same DB as the project Orbit. It is build on Nodejs


It has 2 components:

- Server components in `server/`
- Client `public/app`. The dir is organized based on the functionality of Angular.js components such as `directives`, `controllers`, `filters` ...

We use `gulp` for automation tasks. To run the task type the command `sudo gulp dev`, it will:

- concat & minify all css files
- concat and minify all js files


The main `js` and `css` files are located at `public/dist`. All the templates, controllers, directives... will be processed and outputted to the `public/dist`

By default, the dashboard server uses the port 3004. 


 