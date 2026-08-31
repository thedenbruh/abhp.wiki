## What is that?
`abhp.php`, or the Asset Router is a lightweight, centralized and necessary API endpoint written specifically for sending assets (hats, tools, decals, etc.) to clients. It does not require the database connection to fetch for assets because it works with the `assets` folder.

Citation from `abhp.php`:
```Assets are uploaded manually, by the webserver owner (you). It's up to you to decide whether some asset could be hosted and which assets should be not hosted at all. Of course you can hire people you trust, but that's up to you only. Assets are stored within the "assets" folder, categorized. This means, that you'll have to make categorized folders within the assets folder. Example:```
<pre>
         [ - assets          
              - face          Besides this example, the client
                * 1.png       also should recieve assets via
              - tshirt        such folders.
                * 2.png      
              + shirt       
              + pants        
              + hat         
              + tool        
              + etc.  ]      
</pre>

## Understanding how [abhp] API works.

As it has been said, this project does not require any database connection because it bases its asset storage locally. In fact, this endpoint only works with GET requests, which means that you can access them via your browser or other application which supports such requests.

So, accessing the stuff which is shown down below can be done via `abhp.php?req=request-type`. For retrieving assets you might have to use: `abhp.php?req=asset&type=type&id=id&f=format`. Client example and [abhp]'s compiled releases shown in this repository are retrieving assets in the same way.

<pre>
   help - Shows this page;
   avatarhelp - Help page regarding avatars;
   asset [requires stuff in next order: type,id,f]:
     type - Asset type. There are currently next type of assets:
      - face [formats: 2]
      - tshirt [formats: 2]
      - shirt [formats: 2]
      - pants [formats: 2]
      - hat [formats: 1,2]
      - tool [formats: 1,2]
      - head [formats: 1]
      - torso [formats: 1]
      - larm [formats: 1]
      - rarm [formats: 1]
      - lleg [formats: 1]
      - rleg [formats: 1]
      - decal [formats: 2]
      - sound [formats: 3]
      - mesh [formats: 1,2]
      - script [formats: 4]
</pre>

<pre>
     f - Asset format. There are currently 4 asset formats:
      - Mesh: 1 [.obj]
      - Image: 2 [.png]
      - Sound: 3 [.wav]
      - Script: 4 [.gml]
</pre>