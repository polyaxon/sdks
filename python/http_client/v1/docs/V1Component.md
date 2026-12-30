# V1Component


## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**version** | **float** |  | [optional] 
**kind** | **str** |  | [optional] 
**name** | **str** |  | [optional] 
**description** | **str** |  | [optional] 
**tags** | **List[str]** |  | [optional] 
**presets** | **List[str]** |  | [optional] 
**queue** | **str** |  | [optional] 
**cache** | [**V1Cache**](V1Cache.md) |  | [optional] 
**namespace** | **str** |  | [optional] 
**termination** | [**V1Termination**](V1Termination.md) |  | [optional] 
**plugins** | [**V1Plugins**](V1Plugins.md) |  | [optional] 
**schedule** | **object** |  | [optional] 
**events** | [**List[V1EventTrigger]**](V1EventTrigger.md) |  | [optional] 
**hooks** | [**List[V1Hook]**](V1Hook.md) |  | [optional] 
**dependencies** | **List[str]** |  | [optional] 
**trigger** | [**V1TriggerPolicy**](V1TriggerPolicy.md) |  | [optional] 
**conditions** | **str** |  | [optional] 
**skip_on_upstream_skip** | **bool** |  | [optional] 
**allow_failure** | **bool** |  | [optional] 
**inputs** | [**List[V1IO]**](V1IO.md) |  | [optional] 
**outputs** | [**List[V1IO]**](V1IO.md) |  | [optional] 
**matrix** | **object** |  | [optional] 
**joins** | [**Dict[str, V1Join]**](V1Join.md) |  | [optional] 
**params** | [**Dict[str, V1Param]**](V1Param.md) |  | [optional] 
**strict_params** | **bool** |  | [optional] 
**run_patch** | **object** |  | [optional] 
**patch_strategy** | [**V1PatchStrategy**](V1PatchStrategy.md) |  | [optional] 
**is_preset** | **bool** |  | [optional] 
**is_approved** | **bool** |  | [optional] 
**template** | [**V1Template**](V1Template.md) |  | [optional] 
**build** | [**V1Build**](V1Build.md) |  | [optional] 
**cost** | **float** |  | [optional] 
**run** | **object** |  | [optional] 
**path_ref** | **str** |  | [optional] 
**hub_ref** | **str** |  | [optional] 
**dag_ref** | **str** |  | [optional] 
**url_ref** | **str** |  | [optional] 
**component** | [**V1Component**](V1Component.md) |  | [optional] 
**mount** | **List[object]** |  | [optional] 
**symlink_mode** | **str** |  | [optional] 
**container** | **object** |  | [optional] 
**cmd** | **object** |  | [optional] 
**env** | **Dict[str, str]** |  | [optional] 
**resources** | **Dict[str, object]** |  | [optional] 
**dag** | [**V1DagShortcut**](V1DagShortcut.md) |  | [optional] 
**service** | [**V1ServiceShortcut**](V1ServiceShortcut.md) |  | [optional] 
**environment** | [**V1Environment**](V1Environment.md) |  | [optional] 
**init** | [**List[V1Init]**](V1Init.md) |  | [optional] 
**connections** | **List[str]** |  | [optional] 
**sidecars** | **List[object]** |  | [optional] 
**volumes** | **List[object]** |  | [optional] 
**kubernetes** | [**V1Environment**](V1Environment.md) |  | [optional] 

## Example

```python
from polyaxon_sdk.models.v1_component import V1Component

# TODO update the JSON string below
json = "{}"
# create an instance of V1Component from a JSON string
v1_component_instance = V1Component.from_json(json)
# print the JSON string representation of the object
print V1Component.to_json()

# convert the object into a dict
v1_component_dict = v1_component_instance.to_dict()
# create an instance of V1Component from a dict
v1_component_form_dict = v1_component.from_dict(v1_component_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


