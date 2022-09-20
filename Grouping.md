In order to better optimize our calls, it's important to understanding competing methodologies for optimization in the technologies and how they best work, but more importantly how they can conflict with each other.

## PowerShell Piping

A common method for passing data between cmdlets and functions within PowerShell is to use what's called [[Piping]] (`|`).  When this happens, data is passed from one command to the next. In an ideal situation, there is a pseudo-multi-threaded if there is an array of results from one cmdlet and each resulting element is passed to the next cmdlet on the pipeline. This can allow the data to be processed along each step as quickly as it is generated. Therefore, it is often best for a cmdlet to take the data in and send data out as soon as it can.  This can work well in many situations, but not all.

## API Grouping

When working with making REST API calls, there can be a descent amount of overhead.  In addition, there is usually a very extensive backend solution supporting the data set of the application.  Because of this, the endpoint is often the bottleneck simply because of the nature of HTTP and other technologies.  To optimize these communications, it is very common to request a large amount of data at once from the API Endpoint.  For instance, the [[GW2 API]] will allow you to request up to 200 items in a single query and the performance is not much different than a single item, and is significantly less timewise.

## The Conflict

These two methodologies can be a bit of a conflict.  For instance, if every item that is found on a filter is sent to the command to retrieve it from an API endpoint, it won't be a big deal if you are requesting one or two.  But if you request 10,000 items, this can take over a day (don't ask me how I know).  However, the goal of most functions and cmdlets of PowerShell is to have a single purpose and not having tons of different functions. So, either the PowerShell cmdlet takes data, acts on it, and immediately pumps it out and is inefficient with API endpoints.  Or, break the pipeline arbitrarily and group the requests whether its 1, 2, or 5,000.

## How GW2.PS Works with this

To get around this, we let the PowerShell cmdlets keep the pipeline open and pass the data along as quickly as possible.  However, we created a cmdlet ([[Group-GW2ObjectByCount]]) you can inject into the pipeline to group results into a single request (or requests of a certain max size).  This gives the option of maintain PowerShell-ish when needed but still be able to optimize API calls.  This takes a full dump of the Items from the GW2 API from >24hrs to <10min.

## Commands

* [[Group-GW2ObjectByCount]]