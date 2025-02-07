## Language and Web Framework

### Contenders
- **C# + Razor-Pages**
  - Familiarity with both the language and framework
  - Big enterprise standard
  - Enterprise-grade software
  - Very popular in Denmark
  - Verbose + A lot of boilerplate
  - Compiled => faster execution
  - Founded by Microsoft (Trustworthy)
- **Ruby + Sinatra**
  - No familiarity
  - Interesting (to learn new technologies)
  - Lighter than Go
  - Very readable & learnable
  - Rapid development
  - Interpreted => Slower
    - Reports of lower scalability
- **Go + Gorilla**
  - Compiled => Faster
  - Great for concurrency
  - Not designed for web applications
    - Reports of longer development time
  - DevOps => popular for microservices
  - Founded by Google (Trustworthy)

Process of choosing:
1. List up reason for choosing/not choosing the candidate languages.
2. Have LLM (DeepSeek) rewrite the application logic into all three languages.
3. Choose the language



```ruby
require 'sinatra'
require 'sinatra/reloader' if development? # Optional for development

# Enable sessions if needed
enable :sessions

# Sample routes (adjust according to your needs)
get '/' do
  # Access URL parameters with params[:name]
  # Render template with erb
  erb :index # Assumes index.erb in views/
end

post '/submit' do
  # Access form data with params[:name]
  name = params[:name]
  password = params[:password]
  
  # Example session usage
  session[:user] = name if valid_credentials?(name, password)
  
  # Redirect or render template
  redirect '/dashboard'
end

get '/dashboard' do
  # Protect routes using session
  redirect '/' unless session[:user]
  
  # Pass instance variables to template
  @user = session[:user]
  erb :dashboard
end

# Helper methods
def valid_credentials?(name, password)
  # Your validation logic here
  name == 'admin' && password == 'secret'
end

# Error handling
not_found do
  status 404
  erb :not_found # Assumes not_found.erb template
end

# Example with template variables
get '/hello/:name' do |n|
  @name = n.capitalize
  erb :greeting
end
```