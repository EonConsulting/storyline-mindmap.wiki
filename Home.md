Welcome to the storyline-mindmap wiki!

1. [Installation]
# Storyline MindMap

## Step 1 - Installation:

### Step 1.1

Install Laravel framework. The following command will install the latest version of Laravel with the project name LaravelDefault.

````

composer create-project laravel/laravel LaravelDefault

````

### Step 1.2

Download or Clone Zip from [Github](https://github.com/EonConsulting/storyline-mindmap).

## Step 2 - Configuration:

### Step 2.1

Create a folder called `"Packages"` inside of the root of the Laravel project.

### Step 2.2

Clone the folder from the Git repo (Step 1.2) inside the `Packages` folder.

### Step 2.3

Inside the root Laravel project, open the composer.json file.
In that file, look for: 

````

"autoload" : {
    "psr-4": {
        ...

````

Inside of the `psr-4` tag, load the following: 

````

""EONConsulting\\Storyline\\MindMap\\": "packages/storyline-mindmap/src/","

````

Just as above, except in the components composer.json file:

````

"EONConsulting\\Storyline\\MindMap\\": "src/*"

````

### Step 2.4 - Use as a global function instead of by namespace (Optional) 

Under the `psr-4` but still inside of the `autoload` if the array `files` does not exist, create it like this:

````

"files": [
    ...
]

````

And enter into it:

````

"packages/storyline-mindmap/src/functions.php",

````

And again, in the components composer.json file:

````

"src/Http/functions.php"

````


## Step 3 - Registering the Service Provider

### Step 3.1

Open up `config/app.php`. In the `providers` array, enter the following:

````
EONConsulting\Storyline\MindMap\StorylineMindMapServiceProvider::class,

````

### Step 3.2

In the same file, in the `aliases` array, enter:

````

'StoryineMindMap' => \EONConsulting\Storyline\MindMap\src\Facades\StorylineMindMap::class,

````

## Step 4 - The Finale

In the command line / terminal, enter the following command in the root of the Laravel project:

````

composer dump-autoload -o

````

## Package Assets

The Storyline MindMap Component Uses Go.JS as a Library to create the MindMap Represantation .
The Go.JS Library and Assets are within the assets folder of the Package .

To Use them you would need to publish the vendors with the below command .

````

php artisan vendor:publish

````

## Testing - Generating a MindMap

return storyline_mind_map()->get_mind_map($course, 'JSON');

````