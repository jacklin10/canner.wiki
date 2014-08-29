## Background

Canner has built in facilities to authorize by user and branch.  
You do not have to use this feature however.  
Canner is perfectly suited to the traditional form of authorizing based on the current_user and their roles.

If you look at the canner source in lib/canner/policy you'll see:

```ruby
class Policy

  def initialize(current_user, method, current_branch=nil)
    @current_user = current_user
    @current_branch = current_branch
    @method = method.to_sym
    @roles = fetch_roles
  end

  ... 

end

```

All of you policies will inherit from this Policy.  It does look for the branch but if you don't 
use it the branch will be safely ignored and you can go about your business.

If you aren't using the branch authorization feature then you don't really need to do anything.  
Just don't remove the current_branch parameter.  It'll be gracefully ignored.  

Your model policies don't need to change either.  You just continue writing your `can?` method 
like you would in any other auth solution.

```ruby 
  def can?
    case @method
    when :index
      @current_user.has_role?(:basic)
    else
      false
    end
  end
```
