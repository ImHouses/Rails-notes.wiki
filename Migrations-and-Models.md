# Migration and Models

## About migrations
Migrations are every change we do to the database, they are written in ruby
language and then we can define all the changes we want to do in the database.
The way migrations work is easy, every migration file is like the following
code snippets and, as I said, their functionality is easy:
1. We create a migration file using the following command:
```bash
rails generate migration create_articles
```
The way we name our migration files is according to the thing we want to do,
if we want to create a table then the name would be something like `create_something`,
by other way, if we want to change a table schema we would be writing something
like `add_something_to_tablename`.

2. A Ruby file is created at **db/migrate/** in our project folder, notice that
is a class which extends from **ActiveRecord::Migration[5.0]** and has only one
method empty or not (this depends of what changes we want to do in the schema)
called *change*.
3. The change method is where we define all changes to our schema with the use of
the *add_column* and *create_table* methods that, by inheritance, ActiveRecord::Base provides us.
4. We run the command `rake db:migrate` for running the migration and all
the intended changes will be done.
```ruby
class CreateArticles < ActiveRecord::Migration[5.0]
  def change # The method rails runs to make all the changes to the database.
    create_table :articles do |t| # Create table block.
      t.string :title # Column type :field_name
    end
  end
end
```
And also, for changes to a table
```ruby
class AddDescriptionToArticles
  def change
    add_column :articles, :description, :text
    add_column :articles, :created_at, :datetime
    add_column :articles, :updated_at, :datetime
  end
end
```

Is a fundamental thing remember these two methods that I consider are the key of
this topic:
```
create_table(table_name, options = {})
add_column(table_name, field_name, type, options = {})
```
### Note**
For creating a table there is another way without using a block, which is not the
best but there is this method anyway.
```ruby
class CreateArticles < ActiveRecord::Migration[5.0]
  def change
    create_table :articles
    add_column :articles, :title, :string
    add_column :articles, :description, :text
    add_column :articles, :created_at, :datetime
    add_column :articles, :updated_at, :datetime
  end
end
```
