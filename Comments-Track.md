# JBrowse comments track Documentation

## Why a Comments Track?
When browsing genomes using the JBrowse genome browser, there can be instances when the user needs to leave some comment about a specific region in the window. So the ideal requirement will be to select the specific region and then simply leave a comment on that region without much effort. The comments track feature is based on this primary requirement. 

This primary use case was extended along a collaborative approach. That is, it was identified that multiple users can share their ideas about an interesting region. This requirement is facilitated using the concept of threads. Thus when the first user comments on a region, a comment box appears on the comments track. Preceding users can click on this box to reveal a thread on which everyone can share their ideas. 

## Feature Guide
### A) Starting a new thread
As explained in above section, threads are identified by small dialog like boxes, which we call as `Comment Boxes`, on the comments track. Shown below are the steps for starting a new thread,

1. Add the comments track to the browsing window if not already done.
2. Select the interested region on the window using the highlight option.
3. Reveal the context menu of the comments track and select the start thread option.
4. Provide a title to identify the thread.

At the end of step 4, a comment box should appear on the window along the highlighted region

### B) Making a comment
Once the thread is started, the user can start commenting. JBrowse Comments Track uses `DISQUS`, the most popular comment platform, to facilitate this process. If you are not already familiar with the `DISQUS` platform, a small guide about `DISQUS` is provided at the end in the `DISQUS` Cheat sheet` section. Shown below are the steps of making a comment. 

1. Click on a comment box on the window. This action will reveal a sidebar to the right of the screen, which will display the title of the thread and past comments,if any. 
2. If you are not already signed in to `DISQUS`, you can do so by clicking on the `Login` button in the sidebar and following the instructions provided by `DISQUS`.
3. Click on the text field on the side bar, type your comment, then hit enter to leave the comment
4. You can also upload images to the thread.

### C) Changing the Range
Users have the option to change the region associated with a thread. In the current version of comments track, user needs to provided the new `Start` and `End` manually. Steps for this change are,

1. Right-click on a `Comment Box` to reveal the feature context menu. 
2. Select the `Change Range` option
3. Provide the new `Start` coordinate
4. Provide the new `End` coordinate

After following these steps, the `Comment Box` will be redrawn on the specified range.

Note- If by mistake, the user provides the values such that the `Start` coordinate is larger than the `End` coordinate, these values are swapped automatically to make the `Start` be a lower value than the `End`.

### D) Changing the Title
Users can change the `Title` of a thread. The `Title` is generally shown below the comment box. However it should be noted that in the current version, changing the title in JBrowse will not change the title used in the `DISQUS` platform. To Change the thread title in JBrowse,

1. Right-click on a comment box and select the `Change Title` option.
2. Provide the new `Title` when prompted

### E) Deleting a `Comment Box`
The comment boxes shown in the browsing window can be deleted in the following manner. However, the thread associated with the comment box remains in `DISQUS`. 

1. Right-click on the target `Comment box`
2. Select the option, `Remove thread link`
3. Accept the confirmation prompt

### F) Changing the thread associated with a comment box
The threads that you create in JBrowse are permanently stored in `DISQUS` even when you delete the link as in `section E`. Thus any of these threads can be re-associated with any `Comment Box`. To do so,

1. Right-click on the target `Comment Box`
2. Select option, `Change Associated thread`
3. Provide the `DISQUS Identifier` of the target thread
4. Provide a new `Title` for the `Comment Box` (Optional)

Note - 	providing a non-existing identifier will give an error message
		If a new title is not provided, the title used in the comment box will not be changed. See the Validation section for more details.


## Extra features and Customization
CSS customization can be done by editing the `CSS` rules defined in the `main.css` file inside the `plugins/SocialFeatures/css/` directory

1. Color and Height
The comment boxes are generally `maroon` in color and has a height of 15 pixels. 
To change these styles, edit the `background-color` and `height` properties defined under the `.comment` class rule.

2. When new comments are available in a thread which is showing on the window, the associated `Comment Box` changes its color to `blue`. When the user clicks on a blue color comment box, it is `marked as read` and it will go back to its original color. 
To Change the color of `Unread Comment Boxes`, edit the `.hasComments` css class rule.  

3. The HTML structure required for the side bar is implemented in the main index.html file. The style rules associated for the sidebar are defined in the `sidebar.css` file in the `plugins/SocialFeatures/css/` directory. 

## Components

This section summarizes the model details of the components associated with the comments track. Refer to the `Architecture` section to understand how the elements described under this section behave and are wired together to provide the comment functionality.

### A) CommentFeature Track

The CommentFeature track is implemented based on the `HTMLFeatures` Track. The reason is simple; HTMLFeatures track has already implemented the basic requirement of the comments feature, displaying box like html div elements on the window and rendering them by lazily fetching required data when the user scrolls through. The customization done to extend to CommentTrack level are explained under respective sections.

#### Comment Box
Each comment box is a html div element constructed by first sending data to the `_decorate_feature` function of the `NCList` store to decorate with `getter` and `setter` functions and then adding it to the respective block by sending to the `addFeatureToBlock` function. This div element has an attribute called `feature`, which holds all the information about the track. These data are defined in the `TrackData.json` file associated with the CommentTrack. Metadata about this is explained under the `TrackData Model` subsection.

#### Click behavior 
Clicking on a div element should reload the comments sidebar with the associated thread identifier. Additionally, if the div is marked as having `unread` comments, the div should be reverted back as `read` when clicked. This behavior is defined in the `_defaultConfig -> events -> click` function. 

    events: {
        click: function(){
            var name = this.feature.get('name');
            reload(this.feature.get('thread_id'));
            query('#wrapper').removeClass('toggled');
            query('.sidebar-brand')[0].textContent = name;
            query('.feature.'+this.feature.get('thread_id')).removeClass('hasComments');
            this.feature.set('class_css','');
        }
    }

#### Feature Context Menu
The right-click context menu items are defined under `_defaultConfig -> menuTemlate`. This accepts an `array` in which each `array element` should describe a `menu option`. In the CommentsTrack, each array element has 3 attributes, a label, an action and an icon class. The `label` is the text showing in the context menu option. The action is what it does when selected and the iconclass is a dijit icon and is shown along the label. 

The action in each context menu option takes the form of sending a call to a method with the changed attributes of the feature along with a callback function. This callback function will update the feature associated with each comment box and redraw the track when changes happen to the feature. Shown below is the sample code for `Update Range` option

    { 
        label: 'Update Range',
        action: function() {
            var start = prompt("Enter starting point",500);
            var end = prompt("Enter Ending point",1000);
            var thread = this;
            _this.updateComment({
                feature: this.feature,
                start: start,
                end: end,
                action:"update"
            },function() {
                thread.feature.set('start',start);
                thread.feature.set('end',end);
                thread.track.redraw();
            });
        },
        iconClass: 'dijitIconTask'
    }

#### Track Context Menu
Track context menu is similar to the Feature Context Menu except that actions defined under this menu is effective to the track as a whole, rather than for the individual features. In the first release of Comments track, three options are available; The `Pin to top` option, `Delete Track` option and the `Start new thread` option. Shown below is the code snippet used to add a new option to the exisiting track context menu.

    var o = this.inherited(arguments);
    var track = this;
    o.push.apply(o, [{
        type: 'dijit/MenuSeparator'
    }, {
        label: 'Start New Thread',
        type: 'dijit/MenuItem',
        onClick: function () {
            var name = prompt("Enter title for thread");
            var start = prompt("Enter start position");
            var end = prompt("Enter End position");
            track.updateComment({
                start: start,
                end: end,
                name: name,
                action: "insert"
            }, function (res) {
                var thread_id = res.id;
                startThread('http://jbrowse.org/v2/' + thread_id, thread_id, name);
                track.newFeats.push([0, start, end, "ctgA", thread_id, name]);
                track.redraw();
            });
        }
    }]);

### B) TrackData Model
The model used in CommentFeature track is called Nested Containment List, aka NCList. This is the default store associated with HTMLFeature track and hence CommentsTrack inherits that. NCList provides mechanisms to allow nested elements for optimizing fast retrieval. However CommentFeature track does not make much use of the speed of retrieval factor in the current implementation. 

NCList uses an array representation to store data and defines multiple classes to decorate these arrays later with attributes. We have defined a single class for the requirement of CommentTrack. Thus Each comment array element metadata takes the following form,

[`NCList Class`, `Start`, `End`, `Sequence Id`, `DISQUS Thread Identifier`, `Title`, `Class_css`]

We have also added 2 custom attributes to the NCList model, `host` and `absCount`. The `host` is used to uniquly identify the host server of the JBrowse instance. The `absCount` is total number of created by the `host` in `DISQUS`. These two attributes are used when generating `DISQUS Identifiers` as postfixes to avoid identifier conflicts as described by `DISQUS` documentation. 

The rest of the attributes used has their general behavior. 

### C) DISQUS Controller
All the `DISQUS` related functionalities are implemented in the controller located at `plugins/SocialFeatures/disqus_actions.js`. Following are the list of actions defined in the current implementation of comments track.

1. `disqus_config` : Loading the initial configurations(Loads the identifier_1 thread by default)
2. `reload` : Reloads the comment section displayed on the side bar using the given configurations. The function uses thread identifier in the current implementation as the configuration parameter.
3. `startThread` : Start a new thread and reloads the `DISQUS` comments section. Uses the `url`, `title` and `identifier` parameters to send the call to `DISQUS` API. 

Shown below is the code snippet used for `startThread` action. Other two functions also take a similar structure.

    function startThread(url,identifier,title){
        DISQUS.reset({
            reload: true,
            config: function () {  
                this.page.identifier = identifier;
                this.page.url = url;
                this.page.title = title;
            }
        });
    }

### D) Express Backend
JBrowse can be hosted in any webserver like apache. However for the comment feature to work properly, that is, to make the changes permanent, we need to have a server component to write data back to the `trackData.json` file. The express server component implemented at [https://github.com/pupudu/jBrowse-comment-server](https://github.com/pupudu/jBrowse-comment-server) does that. 

In the express backend, a single endpoint serves the update comment function. The rest endpoint accepts a post request with the `old` and `new` feature data. The generic `File Stream (FS)` module provided by NodeJs is used for reading and writing data to files in `JSON` format. 

The following code snippet shows the approach taken when updating a comment. To view the whole process, refer the `updateThread` route in the express backend application. This code shows how the attributes are modified with respect to the action provided. Also note the sort done at the end of the code. This sorting is done to avoid nested behavior of NCList which could possibly hide comment boxes unexpectedly.

    if(action === 'insert'){
        newId = host+dataObj.absCount;
        newThread[defaultClass.indexOf('thread_id')+1] = newId;
        list.splice(index,0,newThread);
        dataObj.featureCount++;
        dataObj.absCount++;
    }
    else if(action === "remove"){
        list.splice(index,1);
        dataObj.featureCount--;
    }
    else if(action === "update"){
        list[index] = newThread;
    }
    list = list.sort(Comparator);

### E) Sails Hook
The sails-hooks-jbrowse is a sails hook developed for the same task which the Express Backend explained in `part D` above. The motivation for this was mainly driven because the actual server component for JBrowse is being developed using sails. Thus this hook can be installed to the sails core application using the simple, `npm install sails-hooks-jbrowse` command and everything related to the commentsTrack will also be available in the core sails application. 

### F) Side Bar
The side bar used to display `DISQUS` threads is a simple html structure. The styles and also the slide in and out behavior is based on CSS classes, by toggling classes to switch between the two states. This html div component is defined inside the main `index.html` file in which JBrowse is also instantiated.  

## Architecture
This section explains how messages/events are passed to provide the functionality required from the comments track. From a technical point of view, the sub tasks associated are, loading data, modifying feature divs according to user needs, keeping the user notified and saving data back. This section briefly describes these sub tasks and how the messages are passed. However it should be noted that generic things specific to parent components which the commentTrack inherit are not explained here. For details about the parent components, please refer the main JBrowse documentation at [http://gmod.org/wiki/JBrowse_Configuration_Guide#Installation](http://gmod.org/wiki/JBrowse_Configuration_Guide#Installation)

### A) Loading data

At the initial render process of JBrowse window, comment data is loaded and features are extracted by the NCList SeqFeatureStore. Get and Set accessors added using the ArrayRepr class. Once the data is loaded and processed into features, the features are used for rendering an html div element for each thread. 

Additionally, when a change is initiated by a user, the changes are fetched back from the file using the server component of JBrowse. For instance, when a user does a change to comment box, the changes are sent to the server component, processed and written to the `trackData.json` file and are sent back to the front-end as an input to the callback function. This architectural approach was taken to avoid possible inconsistencies which were seen during the testing process of comments track.

Once the data is pumped into a `feature` as explained above, data can be extracted from the `feature` by using its accessors. For example, `this.feature.get('thread_id');` can be called to get the thread_id associated with a div element on the track. 

Moreover, the general flow of messages, when rendering features, inherited from the HTMLFeatures track is interrupted in several places in the `CommentFeature` track. 

1. Inside the `fillFetaures` function to declare logic to avoid propagation of `hide sidebar` event for feature div element clicks. If this logic is not declared, the side bar will hide when a user clicks on a feature div element.

2. Inside the `fillFeatures` function to render newly added features. (See `partB` for more details)

3. Inside the `renderFetaure` function to add additional css classes to the rendered div element. In the current implementation, the `thread identifier` and whatever inside `class_css` attribute is added using the code, `dojo.addClass(featDiv, <class>);`.

### B) Modifying feature divs
When a user trigger a modification such as a range change or a title change, the updateComment method is called with two parameters, an options object and a callback function. 

The options object can contain the old feature, the new attribute values and the action. For example change range action will send the old feature object and the new start and end values as attributes and `update` string as the action to the function as arguments. 

From the updateComment function, an ajax `POST` request is made to the server component at the `updateThread` endpoint using the `dojo/xhr` module with 3 attributes, `old Fetaure`, `new Feature` and the `action`. On success callback, the callback sent as a parameter to the updateComment function is called by passing the response data from the callback. This path will ensure that the changes are reflected on the GUI window only if the tasks at the server component executed successfully.  

In addition to sending the data to the server component to write back to the `trackData.json` file, the changes should be set dynamically in the corresponding features in order to reflect the changes on the window, without having to reload the whole page again. For this, the `feature.set()` method is called inside the callback for the corresponding attributes. 

#### Example 1 
When the range of a `Comment Box` is changed to `3400-5433` the following calls are made,
   `this.feature.set('start', 3400);`
   `this.feature.set('end',5433);`

#### Example 2 
When an thread link is deleted, the following call is made,
 	`this.feature.set('class_css','hidden');`
 	When this call is made, a css class of `hidden` is added to the corresponding feature div element. A css rule is defined in the `main.css` file with `display:none` which will hide the element when the track is redrawn.

This is not the case when starting a new thread. In this case, there is no `feature` to begin with. Thus to make sure the new div is rendered at every track redraw a different approach is taken. 

1. First, a new array variable `newFeats` is declared in the `constructor` of `CommentFeature` track definition. 

2. When a new thread is started, an array element of the form defined under the `Track Data Model` section, is created and pushed to the `newFeats` array. Then under inside the `fillFeatures` function, the `newFeats` variable is iterated to decorate each array element using the `_decorate_feature` function. The `accessors` is generated manually by providing the same class defined in the `trackData.json` file. 

3. Before adding the feature to a block, a pre check is made to ensure that the feature is not already rendered by calling the `_featureIsRendered` function.

4. Each decorated feature is then added to the corresponding block by calling the `addFeatureToBlock` function. The correct block to add is identified by comparing the `start` value of the feature.      

### C) Realtime Updates
One of the fancy features implemented along with the commentTrack is the comment count of each comment box. That is, the number of comments in the thread which resides inside the box is shown to the user under its title. This comment count is updated whenever a new comment appears in a thread. However, apparently, there is an issue with the Web Socket connection which `DISQUS` uses to update the count. Therefore the `DISQUS` API can also be used to get the number of comments. One restriction in using the `DISQUS` API is the limited number of requests allowed per a day(1000). Thus, we have implemented both these approaches so that whichever the best can be used. Both implementations take a similar structure. Shown below is the code for the WS Approach.

    function describeThreads2(callback) {
        DISQUSWIDGETS.getCount({
            reset: true
        });
    
        var threads = $('.disqus-comment-count');
        var changes = [];
        for (var i = 0; i < threads.length; i++) {
            var thread = threads[i];
            var id = thread.dataset.disqusIdentifier;
            var postMessage = thread.innerHTML;
    
            if (!commentStats[id]) {
                commentStats[id] = {};
            }
            commentStats[id].oldMessage = commentStats[id].newMessage || '';
            commentStats[id].newMessage = postMessage;
    
            if (commentStats[id].newMessage !== commentStats[id].oldMessage && postMessage !=="0 Comments" ) {
                changes[id] = 1;
            }
        }
        if (callback) {
            callback(changes);
        }
        dirty = true;
        return changes;
    }

When new comments appear, the comment box changes its color to a different color. This happens at the loading of JBrowse also. Thus, when you load JBrowse, boxes without comments will reside in one color and the rest will show a different color. This update is done using a sequential poll. Shown below is the code snippet used to update the color of comment Boxes.

    describeThreads(function(changes){
        var ids = Object.keys(changes);
        for (var i = 0; i < ids.length; i++) {
            var div = query('.feature.'+ids[i]);
            div.addClass('hasComments');
            if(div[0]){
                div[0].feature.set('class_css','hasComments');
            }
        }
    });

### D) Saving data back to file

When the `POST` request is sent from the CommentFeature track as explained in `part B`, the request arrives at the endpoint provided by the server component. Inside this endpoint, 

1. The sent data is parsed using a `custom json parser`, in order to parse strings to numbers when possible (i.e- '500' -> 500). 

2. The `trackData.json` file is read using the `FS` module and the `nclist` is processed as json by mapping to the `class` defined in the same file. 

3. When the request action is an `update` or `delete`, the corresponding entry from the existing list is fetched based on the `thread identifier`. Then an update or removal of element is done as necessary.

4. When the request action is an `insert`, a new `thread identifier` is generated using the `host` and `absCount` as prefixes. Then the new feature is appended to the list.

5. The endpoint provided by the back-end also does a sort to the `nclist` array in `ascending order` based on the `start` coordinate. This is required because of a feature of NCList data store designed for fast retrieval, and the details are not covered by this documentation. It is sufficient to note that NCList does not behave the way we expect them to, when the `start` coordinate of items is not in ascending order. 

## DISQUS Cheat sheet
`DISQUS` is undoubtedly the most popular comments platform as of now. Given below are few of the most general stuff that can be done using `DISQUS`. 

1. You must be logged into `DISQUS` before making a comment when the host site has disabled anonymous comments. You can signup for a `DISQUS` account or use one of `Twitter`, `Google` or `Facebook` social media accounts to login.

2. When you have multiple accounts in these social media sites, you can combine them together by visiting the `DISQUS` site. This will make a single commenting profile for the user.

3. You can comment text or images.

4. You can reply to comments in a nested structure.

5. You can delete a comment if you are the owner of the comment or if you are assigned as a moderator of the host community

6. A moderator can close a thread which will disallow users to add any more comments to the thread.

7. To load a specific thread to a container, the `DISQUS.reset()` method can be called with `reload` Boolean and `configs` object as paramters. The `config` object should contain the `thread identifier` when reloading and all 3, `url`,`identifier` and `title` when starting a new thread.

8. To get the comment count using the `DISQUS` API, a `GET` request should be sent to the [https://disqus.com/api/3.0/threads/list.json](https://disqus.com/api/3.0/threads/list.json) endpoint. 

9. To visualize the comment count on a `DOM` element, `class` should be set to `disqus-comment-count` and the `data-disqus-identifier` should be set to the `thread identifier` of the target `dom element`.

10. To reload the comment count elements, the `DISQUSWIDGETS.getCount({reset: true})` method should be called.  

## Future Improvements
1. Users can be given the options to change `Comment Box` colors from the JBrowse itself, without having to edit css files

2. Showing the number of new comments on the comment box, when new comments are available. In the current implementation, this stat already processed and sent to the front-end. What is required is a way to display it on the comment box

3. Allow comment moderators to remove a thread permanently from `DISQUS` when needed, without having to go to the `DISQUS` admin panel

4. When one user does a change to the track, publish the event to all online users and update the window of all users in real-time. I believe that this can be done using a publisher subscriber module like faye. 
Also, since the methodology of manually rendering elements is discovered, the commentTrack can take control of all render tasks to simplify the process of redrawing the track without having to reload the window again to fetch data from the backend. 

5. Mark threads with no comments with a separate style

6. Make the title change result to be effective on `DISQUS` platform as well.
