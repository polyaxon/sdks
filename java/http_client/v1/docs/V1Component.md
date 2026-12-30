

# V1Component


## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**version** | **Float** |  |  [optional] |
|**kind** | **String** |  |  [optional] |
|**name** | **String** |  |  [optional] |
|**description** | **String** |  |  [optional] |
|**tags** | **List&lt;String&gt;** |  |  [optional] |
|**presets** | **List&lt;String&gt;** |  |  [optional] |
|**queue** | **String** |  |  [optional] |
|**cache** | [**V1Cache**](V1Cache.md) |  |  [optional] |
|**namespace** | **String** |  |  [optional] |
|**termination** | [**V1Termination**](V1Termination.md) |  |  [optional] |
|**plugins** | [**V1Plugins**](V1Plugins.md) |  |  [optional] |
|**schedule** | **Object** |  |  [optional] |
|**events** | [**List&lt;V1EventTrigger&gt;**](V1EventTrigger.md) |  |  [optional] |
|**hooks** | [**List&lt;V1Hook&gt;**](V1Hook.md) |  |  [optional] |
|**dependencies** | **List&lt;String&gt;** |  |  [optional] |
|**trigger** | **V1TriggerPolicy** |  |  [optional] |
|**conditions** | **String** |  |  [optional] |
|**skipOnUpstreamSkip** | **Boolean** |  |  [optional] |
|**allowFailure** | **Boolean** |  |  [optional] |
|**inputs** | [**List&lt;V1IO&gt;**](V1IO.md) |  |  [optional] |
|**outputs** | [**List&lt;V1IO&gt;**](V1IO.md) |  |  [optional] |
|**matrix** | **Object** |  |  [optional] |
|**joins** | [**Map&lt;String, V1Join&gt;**](V1Join.md) |  |  [optional] |
|**params** | [**Map&lt;String, V1Param&gt;**](V1Param.md) |  |  [optional] |
|**strictParams** | **Boolean** |  |  [optional] |
|**runPatch** | **Object** |  |  [optional] |
|**patchStrategy** | **V1PatchStrategy** |  |  [optional] |
|**isPreset** | **Boolean** |  |  [optional] |
|**isApproved** | **Boolean** |  |  [optional] |
|**template** | [**V1Template**](V1Template.md) |  |  [optional] |
|**build** | [**V1Build**](V1Build.md) |  |  [optional] |
|**cost** | **Float** |  |  [optional] |
|**run** | **Object** |  |  [optional] |
|**pathRef** | **String** |  |  [optional] |
|**hubRef** | **String** |  |  [optional] |
|**dagRef** | **String** |  |  [optional] |
|**urlRef** | **String** |  |  [optional] |
|**component** | [**V1Component**](V1Component.md) |  |  [optional] |
|**mount** | **List&lt;Object&gt;** |  |  [optional] |
|**symlinkMode** | **String** |  |  [optional] |
|**container** | **Object** |  |  [optional] |
|**cmd** | **Object** |  |  [optional] |
|**env** | **Map&lt;String, String&gt;** |  |  [optional] |
|**resources** | **Map&lt;String, Object&gt;** |  |  [optional] |
|**dag** | [**V1DagShortcut**](V1DagShortcut.md) |  |  [optional] |
|**service** | [**V1ServiceShortcut**](V1ServiceShortcut.md) |  |  [optional] |
|**environment** | [**V1Environment**](V1Environment.md) |  |  [optional] |
|**init** | [**List&lt;V1Init&gt;**](V1Init.md) |  |  [optional] |
|**connections** | **List&lt;String&gt;** |  |  [optional] |
|**sidecars** | **List&lt;Object&gt;** |  |  [optional] |
|**volumes** | **List&lt;Object&gt;** |  |  [optional] |
|**kubernetes** | [**V1Environment**](V1Environment.md) |  |  [optional] |



