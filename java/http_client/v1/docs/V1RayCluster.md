

# V1RayCluster


## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**kind** | **String** |  |  [optional] |
|**entrypoint** | **String** |  |  [optional] |
|**runtimeEnv** | **Object** |  |  [optional] |
|**metadata** | **Map&lt;String, String&gt;** |  |  [optional] |
|**rayVersion** | **String** |  |  [optional] |
|**head** | [**V1RayReplica**](V1RayReplica.md) |  |  [optional] |
|**workers** | [**Map&lt;String, V1RayReplica&gt;**](V1RayReplica.md) |  |  [optional] |
|**enableInTreeAutoscaling** | **Boolean** |  |  [optional] |
|**autoscalerOptions** | [**V1RayAutoscalerOptions**](V1RayAutoscalerOptions.md) |  |  [optional] |



