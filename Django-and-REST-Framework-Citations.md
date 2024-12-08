# Django- and REST Framework-related Citations
#### Citation 1
This https://docs.djangoproject.com/en/5.1/topics/pagination/ helped us to understand how to paginate objects in Django. This was used in chartreuse/api_handling/users.py to paginate the users.

#### Citation 2
* https://docs.djangoproject.com/en/5.1/topics/testing/overview/
* https://docs.djangoproject.com/en/5.1/topics/testing/tools/#overview-and-a-quick-example
<br>
These sources helped us to understand how to write tests in Django. This was used in chartreuse/tests.py to write tests for the User model.

#### Citation 3
This https://docs.djangoproject.com/en/3.2/_modules/django/contrib/auth/password_validation/ helped us to understand how to validate passwords in Django. This was used in chartreuse/api_handling/users.py to validate passwords.

#### Citation 4
This https://docs.djangoproject.com/en/5.1/ref/models/fields/#choices helped us to understand how to use choices in Django models. This was used in chartreuse/models.py to use choices in the User model.
#### Citation 5
https://medium.com/@katheller/how-to-use-get-object-in-drf-generics-views-examples-a7b879ff2d50#:~:text=In%20Django%20REST%20Framework%2C%20if%20you%20override%20the,expected%20because%20any%20permission%20was%20taken%20into%20consideration. (Author Katarzyna Antonik-Heller May 19,2023) To learn how to override get_object

#### Citation 6
This https://www.geeksforgeeks.org/user-authentication-system-using-django/ helped with understanding how to set up user authentication in Django.

#### Citation 7
This https://docs.github.com/en/rest/activity?apiVersion=2022-11-28 helped with understanding how to use the GitHub API. This was used in chartreuse/api_handling/github.py to use the GitHub API.

#### Citation 8
Used https://www.linkedin.com/pulse/creating-api-documentation-django-swagger-atomixweb-15twf/ and
https://www.515tech.com/post/swagger-for-django-creating-useable-api-documentation to understand how to create API documentation in Django. This was used in chartreuse/urls.py and chartreuse_admin/settings.py and chartreuse_admin/urls.py to create API documentation.

#### Citation 9
Used https://www.django-rest-framework.org/api-guide/viewsets/#example_3 to understand how to use viewsets in Django. This was used in chartreuse/api_handling/users.py and chartreuse/api_handling/likes.py to use viewsets.

#### Citation 10
Used https://www.linkedin.com/pulse/creating-api-documentation-django-swagger-atomixweb-15twf/ to understand how to create API documentation in Django. This was used in chartreuse/api_handling/users.py and chartreuse/api_handling/likes.py to create API documentation.

#### Citation 11
Used https://docs.djangoproject.com/en/5.1/ref/templates/language/#:~:text=If%20you%20use%20%7B%25%20extends,your%20base%20templates%20are%20better. to understand how to do template inheritance in a Django project with base.html and homepage.html and error.html. 2024-10-11.

#### Citation 12
https://docs.djangoproject.com/en/5.1/ref/templates/builtins/ Accessed: October 6 2024
Learned how to input a URL tag to use in a form. We initially ran into the issue of form's not working due to the requests loop. This allows us to use the same URL in the loop over and over again. 

#### Citation 13
Used https://www.youtube.com/watch?v=hA_VxnxCHbo&t=570s Youtube video by the user: The Dumbfolds (Accessed October 7, 2024) For helping how to write Django views tests and testing their logic. This idea was used in test_project_views.py for the whole document.

#### Citation 14
Used Django's documentation for setting/rendering/displaying times in aa different timezone. Used template tags to render time to MST (in base.html), https://docs.djangoproject.com/en/5.1/topics/i18n/timezones/, 2024-11-20.

***
# General Knowledge Citations  
We additionally used the following resources for gaining general knowledge about Django and REST Framework:
* https://www.rootstrap.com/blog/automating-django-rest-apis-documentation-made-easy-with-drf-spectacular-part-2
* https://drf-spectacular.readthedocs.io/en/latest/
* https://rohitkrgupta.medium.com/swagger-with-django-made-easy-a-drf-spectacular-explainer-20b18bb4c33c