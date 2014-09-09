The API for services is changing in 4.x, and existing services will no longer work without some updates. This guide attempts to highlight some of the important changes. A basic rundown of the functions involved are provided in [Service API](Service API), and if there are any questions the source code is the source of truth.

## Highlights

Services initially operated on two critical abstractions and concepts. The first was the concept of a `Context`. There were different `Contexts` depending upon the TLO the service was executing on. These existed from a time before CRITs was fully utilizing MongoEngine, so the abstraction was warranted. Now that we have objects to pass around `Contexts` are no longer necessary and have been removed in 4.x and beyond. The second abstraction was the `ServiceConfigOption` which attempted to standardize the kinds of options, presentation and validation involved in writing a service. The end result of this abstraction, and an upside to it, was that from a service author's perspective options were easy. Everything was handled for you. The downside was that if you wanted to do something slightly abnormal with your options you either couldn't or had to jump through some pretty drastic hoops. This became painfully evident when we wanted to add the ability to dynamically generate a run-time form for a service based upon the user running it. For example, there was no good way to declare default values for an `api_key` option based upon who ran the service. Thus, the decision was made to push configuration and run-time options out of the core and into services. The end result is more work for service authors, but also more flexibility.

## Details

### General

Some of the class-level attributes your service used to define are no longer required and some new ones have been added. In particular, the `type_` attribute is no longer required and can be safely removed, while a `description` attribute should be set to a string with a short description of your service.

If your service requires no configuration (or run-time) options then you can jump right to the `_scan to run` section.

### ServiceConfigOption to forms

As discussed above, ServiceConfigOptions are no longer used. Instead you want to convert them to Django form fields. If your service requires configuration options and run-time options it is recommended to have two different forms. For details of how to use the forms and what functions to use in your services please see [Service API](Service API).

### Configuration and run-time functions

As discussed in [Service API](Service API) you need to manage your own configuration and run-time options. That page contains details on what the functions are and what you need to do. Between ServiceConfigOptions migrating to Django forms and these functions, this is where you will spend the most of your time during conversion. The [Service API](Service API) page details everything you need to know.

### _scan to run

Your service no longer needs a `_scan` function. It has been renamed to `run` and looks like this

    def run(self, obj, config):

The `obj` parameter is a CRITs TLO for you to do with as you please. This includes accessing attributes, reading filedata (if it exists), etc. The `config` parameter is a dictionary which contains the combined configuration and run-time dictionary so that your service can decide what to do.