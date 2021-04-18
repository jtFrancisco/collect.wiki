
# Set up a new Rails app and integrate the Collect gem.
We are going to build a rails app that lets users collect tree data in the field with ODK Collect and then sync their data with the Rails application named 'collect_app'. By the end of the tutorial you will have a working example up and running.

### Step 1
Create a new Rails application with a PostgreSQL database.

    $ rails new collect_app --database=postgresql

After your app is built, cd into the project.

### Step 2
Create the database

    $ rails db:create

### Step 3
Start the server.
Navigate to localhost:3000 to make sure you are up and running.

    $ rails s

### Step 4
This application will let users submit tree surveys that show the tree's species and gps coordinates.
Generate a scaffold for trees.

    $ rails g scaffold trees species:string coordinates:jsonb metadata:jsonb

### Step 5
Migrate the database

    $ rails db:migrate

### Step 6
In config/routes.rb add these lines:  

    root to: 'trees#index'
    resources :trees 

### Step 7
Install Active Storage so that you can store your form files.

    $ rails active_storage:install

### Step 8
Migrate the database.

    $ rails db:migrate

### Step 9
Collect requires your app to have an environment variable called 'DOMAIN'. So, we are going to add Figaro to the app to handle the environment variable.

Add the Figaro gem:

    gem 'figaro'

Install Figaro:

    $ bundle install

    $ bundle exec figaro install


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

    $ bundle install

### Step 13
Run the Responders generator to install the responders gem.

    $ rails g responders:install

### Step 14
Run the Collect generator to install the collect gem.

    $ rails g collect:install

### Step 15
Collect will add a migration for a 'forms' table. So, migrate the database.

    $ rails db:migrate

### Step 16
Update the odk_controller to account for our tree model.

In controllers/collect/odk_controller.rb
1. replace the entire set_example(record) **[lines 33-47]** method with the following:

        def set_tree_survey(record)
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


 2. replace the prepare_object(model, record) **[lines 76-85]** method with this:


        def prepare_object(model, record)
          puts "==============> #{model}"
          case model
          when 'tree_survey'
            set_tree_survey(record)
          else
            nil
          end unless model.nil? && record.nil?
        end


### Step 17
1.  Navigate to:

  http://localhost:3000/collect/forms

2.   Navigate to:

  http://localhost:3000/collect/forms/new

3. Fill out the form with this:

**Name:** tree_survey

**Description:** A survey for collecting tree data.

**Document:** Upload the xml file found here: 

collect_app/test/fixtures/files/tree_survey.xml


### Step 18 - Ngrok setup
In order to test out the app in a development environment we need Ngrok.

**If you already have Ngrok set up on your machine skip down to "Once you have Ngrok downloaded..."**

If you don't have Ngrok installed on your machine and you use Homebrew then you can use:

    $ brew install --cask ngrok

Or you can follow the installation instructions here: 

https://ngrok.com/product

**Once you have Ngrok downloaded do the following:**


 1. Open a new terminal window

 2. Run this command

    $ ngrok http 3000

You will see the output that looks like this but with different values:

    Session Status                online
    Session Expires               1 hour, 28 minutes
    Update                        update available (version 2.3.38, Ctrl-U to update)
    Version                       2.3.35
    Region                        United States (us)
    Web Interface                 http://127.0.0.1:4040
    Forwarding                    http://37a37a991be0.ngrok.io -> http://localhost:3000
    Forwarding                    https://37a37a991be0.ngrok.io -> http://localhost:3000

    Connections                   ttl     opn     rt1     rt5     p50     p90
                                  0       0       0.00    0.00    0.00    0.00


Copy the **Forwarding value with https** that you see in your terminal window:

For example, I would copy: https://37a37a991be0.ngrok.io


**Paste that value in the config/application.yml file as the 'DOMAIN' variable.**

    production:
    development:
      DOMAIN: "https://37a37a991be0.ngrok.io"


### Step 19
Now, that you have set up Ngrok, you should add this to the bottom of your config/environments/development.rb:

    config.hosts.clear

### Step 20
Restart the server to get these changes to work:

    $ rails s


**Now your app is up and running and you are ready to go collect data!**


### Step 21
Now, we have to install and configure ODK Collect.

 1. Install the ODK Collect app in your Android device.

 2. Open the ODK Collect app.

 3. Click the **menu icon** in the top right corner.

 4. Select **'General Settings'**.

 5. Select **'Server'**.

 6. Adjust the following settings:

**Type:** ODK

**URL:** https://37a37a991be0.ngrok.io/collect/

*This url must be the same as the DOMAIN environment variable set in config/application.yml 

**PLUS /collect**

So, it is the domain with /collect added at the end of the domain.

*Custom server paths* 

**Form list path:** /formList

**Submission path:** /submission

7. Go back to the ODK Collect main menu and select **"Get Blank Form"**.

8. Select "Get selected"

9. Select "Fill Blank Form" and fill out the tree survey, save form and exit when competed.

10. Select "Send Finalized Form" to send the completed form to server (this will send a form submission to your Rails app). 


**Check your app and you should have a new tree saved in the database!**


