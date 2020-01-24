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