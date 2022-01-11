# Different kinds of single function dispatching patterns

## Flat input/output translation

Here, all input arguments and output can be treated independently.

## Nested/dependent input/output translation

Here, the way we translate arguments may depend on other argument values. 

For example, say we have a function that produces a model given a source (where the data is -- audio and annotations) and tags (the categories we want to model for). 

```python
def f(source, tags): ...
```

In the above, we cannot present a list of tags to choose from before we know what the source is.

Perhaps something like what's below might help?

```python
def get_available_sources(*prev_inputs):
    return list_of_available_sources # somehow
def get_available_tags(*prev_inputs):
    return list_of_available_tags # somehow
def get_min_bt_for_seleted_source_tags(*prev_inputs):
    return min_bt # somehow
function_args = [{
    name: 'source',
    type: 'string',
    available_values: get_sources
}, {
    name: 'tags',
    type: 'array',
    available_values: get_tags_for_selected_source
    min_length: 2,
}, {
    name: 'bt',
    type: 'number',
    min: get_min_bt_for_seleted_source_tags
    max: get_max_bt_for_seleted_source_tags
}]
```

## Resources that might help for input/output trans:

```
py2api/py2api/py2rest/input_trans.py
transform_args and input_output_decorator functions in py2mint/deco.py, and others in that module
```

# Aggregate elements

https://stackoverflow.com/questions/56673277/plotly-dash-aggregate-inputs-and-outputs-to-reflect-complex-python-objects
How can I use the aggregate of several html elements to signify an object. For example, say I had a python object named TaggedCoordinates, whose instances had attributes t.x, t.y, and t.tag. If I wanted to display such an instance in a page, or have a form to ask the user to input one, I’d use two numerical elements for x and y, and a string element for tag. In a call back, I’d have something like

```python
@callback(output, [input], [State(x_id), State(y_id), State(tag_id)])
def store_tagged_coordinate(x, y, tag):
	pass
```

But I would much rather have something like:

```python
@callback(output, [input], [State(tag_coord_id)])
def store_tagged_coordinate(tag_coord):
	pass
```

How can I achieve something like that?

I could group the html elements in a div with a specific id (say `tag_coord_id`), but how would I then make dash understand that I want to get a "struct" or dict of it's constituents as a single python `tag_coord` variable.

```python
from dataclasses import dataclass

@dataclass
class TaggedCoord:
    x: float
    y: float
    tag: str
        
def obj_for_div(d):
    return TaggedCoord(*[c.value for c in d.children])
```
