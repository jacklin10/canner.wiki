## Background

Typically you'll only need to authorize an particular action by the currently authenticated user and their role.  
In the event that you need to authorize by an additional criteria like a store branch for example, canner can help.

An example of this use case is for an app that manages different store branches or locations.  You may have a user that is a manager of one particular store location and as a manager they have access to sensitive information about that store. 

You may not want that user to have the same access at another store. So now your authorization gets a little more complicated.

Instead of answering the question: 

_Can the current user access the sales report?_

You're answering the question:

_Can the current user access the sales report for location x?_

## Feeding Canner your Branch

When you install canner the generator will create a `base_policy` for you.
This base policy accounts for a branch in its initializer.  

Canner assumes your controller ( more than likely in your application_controller ) has a method named 
`current_branch`.  This is similar to the current_user concept which you've likely seen before.

That's all you need to do to prepare canner to handle branches within your app.  

If you have a different controller method that handles your current branch you can override the `canner_branch`
method in your controller.

```  
  def canner_branch
    Store.find_by_location(@current_user.location)
  end
```

## Answering the Authorization Question

There are two ways you might want to answer this question.  
The first is in the form of a scope.  An example for this case would be if you wanted to limit 
a list of orders for a particular store branch.

Lets assume you have an Order model.  The first thing you'll do is generate the canner policy for this model:

`rails g canner:policy order`

In the generated OrderPolicy class you'll notice this method is stubbed for you by default: 

```  
  def canner_scope
    case @method
    when :index
      Order.all
    else
      Order.none
    end
  end
```

The following will ensure only the orders for the current branch are displayed.

```  
  def canner_scope
    case @method
    when :index
      Order.where(branch: @current_branch)
    else
      Order.none
    end
  end
```

Or maybe you want to display only the Orders the current user has created in the current branch: 
```  
  def canner_scope
    case @method
    when :index
      Order.where(branch: @current_branch, created_by: @current_user)
    else
      Order.none
    end
  end
```

To use this authorization scope you'll include this in your OrdersController's index action.

` @orders = canner_scope(:index, :order) `

Another way you'll need to answer the authorization question is by preventing access to a particular action all together.

Lets take the same model and policy as above.  This time we want to prevent certain users from placing orders.
Maybe we have a banned list of problem customers... the ones who aren't always right.

In this case we'll complete the can? method.  The generator will build the following for you:

```
  def can?
    case @method
    when :index
      # has_role?(:admin)
    else
      false
    end
  end
```

Lets make this a little more useful 

````
  def can?
    case @method
    when :new
      @current_user.banned?(@current_branch) ? false : true
    else
      false
    end
  end
```

Now if a user attempts to create a new order at a branch they have been banned from we can display
a polite message letting them know they no longer have access to do so. 

More commonly you'll use this method to determine what actions a user can hit by role like this:

```
  def can?
    case @method
    when :edit, :update, :destroy
      @current_user.has_role?(:admin)
    when :index, :new, :create
      @current_user.has_role?(:guest)
    else
      false
    end
  end
```

If you have complicated rules and several actions you might get more creative with your can? method.  

Canner intentionally doesn't provide any magic for the authorization policies.  Its better to be able to clearly
see what is going on and not taken by surprise later.
