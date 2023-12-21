Backend
--------

The functions from each application is stored inside views.py file.
      
        django/login/account/userlogin/views.py

Funtcions
-----------

The funtionallity is imported from django libaries.
As an example see the funtion for user regristation.
        
        def register(request):
    """This function is defined for user registration"""
    if request.method == 'POST':
        #user myUserCreationForm to render register.html
        user_form = myUserCreationForm(request.POST)
        if user_form.is_valid():
            # create a new user object
            new_user = user_form.save(commit=False)
            new_user.set_password(
                user_form.cleaned_data['password1']
            )
            new_user.save()
            context = {"new_user":new_user}
            return render(
                request,
                'userlogin/register_done.html',
                context
            )
        else:
            print(user_form.errors)
    else:
        user_form = myUserCreationForm()
    return render(
        request,
        'userlogin/register.html',
        {"user_form":user_form},
        )

This code conatains variables from the django dependencies. 

The code linked the funtionallity to the html file and returns them regarding the if else statement.


Urls
-------
The urls.py file conatians the structure and routing for the functionallity and can be found here:

     django/login/account/userlogin/urls.py