
# Set up a new Rails app and integrate the Collect gem.
We are going to build a rails app that lets users collect tree data in the field with ODK Collect and then sync their data with the Rails application named 'collect_app'. By the end of the tutorial you will have a working example up and running.

### Step 1
Create a new Rails application with a PostgreSQL database.
`$ rails new collect_app --database=postgresql`

### Step 2
Create the database
`$ rails db:create`

### Step 3
Start the server.
Navigate to localhost:3000 to make sure you are up and running.
`$ rails s`

### Step 4
This application will let users submit tree surveys that show the tree's species and gps coordinates.
Generate a scaffold for trees.
`$ rails g scaffold trees species:string coordinates:jsonb metadata:jsonb`

### Step 5
Migrate the database
`$ rails db:migrate`

### Step 6
In config/routes.rb add these lines:  

    root to: 'trees#index'
    resources :trees 

### step 7
Install Active Storage so that you can store your form files.
`$ rails active_storage:install`

### Step 8
Migrate the database.
`$ rails db:migrate`

### Step 9
Collect requires your app to have an environment variable called 'DOMAIN'. So, we are going to add Figaro to the app to handle the environment variable.

Add the Figaro gem:
`gem 'figaro'  `

Install Figaro:
`$ bundle install`
`$ bundle exec figaro install`

### Step 10
  Add this to config/application.yml:

       production:
        development:
          DOMAIN: "we-will-change-this-later"

### Step 11
Now, we are finally ready to add the Collect gem.
Collect requires you to have three gems installed: Collect, Crack, and Responders.
So, add these to your gemfile:

    gem 'crack'
    gem "responders"
    gem 'collect', github: 'donBigote/collect', branch: 'main'

### Step 12
Now, install these gems
`$ bundle install`

### Step 13
Run the Responders generator to install the responders gem.

    $ rails g responders:install

### Step 14
Run the Collect generator to install the collect gem.
`$ rails g collect:install`

### Step 15
Collect will add a migration for a 'forms' table. So, migrate the database.
`$ rails db:migrate`

### Step 17
  Take this excel file:
  tree_survey.xlsx

  upload it in:
  https://getodk.org/xlsform/

  then download the resulting xml file:
  tree_survey.xml

### Step 18
  navigate to:
  http://localhost:3000/skooter/forms/new

### Step 19
  Fill out the form like this:
  Name: tree_survey
  Description: tree_survey  
  Upload: tree_survey.xml

### Step 20
Open another terminal window from the project location
Run:
`$ ngrok http 3000`
* You will need to set up ngrok on your machine for this to work

Then, copy the forwarding url:  
for example:
https://52b50869d779.ngrok.io

And paste it in your config/application.yml:

    production:
    development:
      DOMAIN_PORT: "443"
      DOMAIN: "https://52b50869d779.ngrok.io"

Add this line to the bottom of your development.rb

`config.hosts.clear`


Restart the server:

`$ rails s`


### Step 21

  Set up ODK Collect config in ODK Collect

  Get tree survey form

  Fill out survey

  Send survey to the app's server

### Step 22
  In controllers/skooter/odk_controller.rb

    1. replace the set_example(record) function with this:

    def set_tree(record)
      puts "=======================XML Object======================="
      puts "### XML Object: #{record}"
      puts "=======================XML Object======================="

      t = Tree.new()
       t.species = record[:species]
        if record[:coordinates] == nil
          t.coordinates = {"lat"=>"0.0", "lng"=>"0.0"}
        else  
          t.coordinates = set_coordinates(record)
        end
        t.metadata = set_metadata(record)
      t
    end

    2. replace the prepare_object(model, record) block with this:

      def prepare_object(model, record)
        puts "==============> #{model}"
        case model
        # This 'example' must be the name of the xml file, the name, and the 
        # description from http://localhost:3000/skooter/forms
        # example should be the name of the model in the example, too.
        when 'tree_survey'
          set_tree(record)
        else
          nil
        end unless model.nil? && record.nil?
      end

###Step 23

  Fill out the form and send it to the server

  Refresh your trees/index page and you should see a new tree saved in the database.

### Step 24
After you set up authorization go to `controllers/skooter/odk_controller.rb`:

and uncomment line 6:

`before_action :check_auth`

You can also control access to the forms pages in the Rails app by using a before_action in `controllers/skooter/forms_controller.rb`:
