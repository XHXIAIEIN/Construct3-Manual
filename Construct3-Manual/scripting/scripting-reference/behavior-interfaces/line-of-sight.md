---
title: "Line-of-sight behavior script interface"
source: "https://www.construct.net/en/make-games/manuals/construct-3/scripting/scripting-reference/behavior-interfaces/line-of-sight"
release: 515.2
---

## On this page

- [Examples](#examples)
- [Line-of-sight behavior APIs](#line-of-sight-behavior-apis)
- [ILOSBehaviorRay interface](#ilosbehaviorray-interface)

---

The `ILOSBehaviorInstance` interface derives from [IBehaviorInstance](../../../scripting/scripting-reference/object-interfaces/ibehaviorinstance.md) to add APIs specific to the [Line-of-sight behavior](../../../behavior-reference/line-of-sight.md).

An additional `ILOSBehaviorRay` interface is returned by the `castRay()` method.

## Examples

See the [Scripting raycasting example](https://editor.construct.net/#open=script-raycasting) for a demonstration of using the `castRay()` method to perform raycasting.

## Line-of-sight behavior APIs

**range**  
Set or get the maximum distance in pixels that line-of-sight can reach. If an object is further away than this distance, the object will never have line-of-sight to it, even if the intervening space is clear.

**coneOfView**  
Set or get the angle in radians of the cone of view in which the object can have line-of-sight to other objects, relative to the current angle of the object.

> **Tip**  
> This is only applicable to 2D checks.

**addObstacle(iObjectClass)**  
If the *Obstacles* property is *Custom*, adds the given [IObjectClass](../../../scripting/scripting-reference/object-interfaces/iobjectclass.md) as another kind of object to count as an obstruction to line-of-sight.

> **Tip**  
> Note that while this is a method for the instance, it affects the entire behavior.

**clearObstacles(iObjectClass)**  
If the *Obstacles* property is *Custom*, clears all obstacles added with the `addObstacle()` method.

> **Tip**  
> Note that while this is a method for the instance, it affects the entire behavior.

**hasLOStoPosition(x, y)**  
Returns a boolean indicating if the object currently has line-of-sight to a position in layout co-ordinates, respecting the range and (for 2D only) the cone of view.

**hasLOStoPosition3d(x, y, z)**  
Returns a boolean indicating if the object currently has line-of-sight to a position in layout co-ordinates, respecting the range and (for 2D only) the cone of view.

**hasLOSBetweenPositions(fromX, fromY, fromAngle, toX, toY)**  
Returns a boolean indicating if there is line-of-sight between any two positions in the layout, instead of using the object's own position. This respects the range, and the 2D variant respects the cone of view based on *fromAngle* which is in radians.

**hasLOSBetweenPositions3d(fromX, fromY, fromZ, toX, toY, toZ)**  
Returns a boolean indicating if there is line-of-sight between any two positions in the layout, instead of using the object's own position. This respects the range, and the 2D variant respects the cone of view based on *fromAngle* which is in radians.

**castRay(fromX, fromY, toX, toY, useCollisionCells = true)**  
Check for obstacle intersection between any two positions in the layout, returning a `ILOSBehaviorRay` interface representing the result. Check the `didCollide` property of the returned interface to identify if an intersection was found. The other properties of the interface indicate the hit position, normal and reflection angle, if an intersection was found. For more information see the documentation of the `ILOSBehaviorRay` interface below. The *useCollisionCells* parameter specifies whether to use the [collision cells optimisation](https://www.construct.net/en/blogs/ashleys-blog-2/collision-cell-optimisation-914) when testing line of sight. Usually this is faster, but in some cases over extremely long distances it can be slower.

> **Tip**  
> This method ignores the range and cone of view, to allow raycasting anywhere in the layout.

**castRay3d(fromX, fromY, fromZ, toX, toY, toZ, useCollisionCells = true)**  
Check for obstacle intersection between any two positions in the layout, returning a `ILOSBehaviorRay` interface representing the result. Check the `didCollide` property of the returned interface to identify if an intersection was found. The other properties of the interface indicate the hit position, normal and reflection angle, if an intersection was found. For more information see the documentation of the `ILOSBehaviorRay` interface below. The *useCollisionCells* parameter specifies whether to use the [collision cells optimisation](https://www.construct.net/en/blogs/ashleys-blog-2/collision-cell-optimisation-914) when testing line of sight. Usually this is faster, but in some cases over extremely long distances it can be slower.

> **Tip**  
> This method ignores the range and cone of view, to allow raycasting anywhere in the layout.

**ray**  
Returns the `ILOSBehaviorRay` interface representing the result of the last `castRay` method call.

## ILOSBehaviorRay interface

This interface is used to represent the result of a call to `castRay()`. All its properties are read-only.

**didCollide**  
Read-only boolean indicating whether an intersection was found.

> **Tip**  
> The rest of the properties on this interface are only set if `didCollide` is `true`.

**hitX**  
If *didCollide* is true, the read-only position of the first obstacle the ray intersected, in layout co-ordinates. The methods return two or three values at the same time as an array.

**hitY**  
If *didCollide* is true, the read-only position of the first obstacle the ray intersected, in layout co-ordinates. The methods return two or three values at the same time as an array.

**hitZ**  
If *didCollide* is true, the read-only position of the first obstacle the ray intersected, in layout co-ordinates. The methods return two or three values at the same time as an array.

**getHitPosition()**  
If *didCollide* is true, the read-only position of the first obstacle the ray intersected, in layout co-ordinates. The methods return two or three values at the same time as an array.

**getHitPosition3d()**  
If *didCollide* is true, the read-only position of the first obstacle the ray intersected, in layout co-ordinates. The methods return two or three values at the same time as an array.

**hitDistance**  
If *didCollide* is true, the read-only distance between the ray start point and the hit position.

**hitUid**  
If *didCollide* is true, the read-only UID of the instance that was the first obstacle the ray intersected.

**getNormalX(length)**  
If *didCollide* is true, returns a position at a given distance along the surface normal vector. The `getNormal()` and `getNormal3d()` variants returns two or three values at the same time as an array.

**getNormalY(length)**  
If *didCollide* is true, returns a position at a given distance along the surface normal vector. The `getNormal()` and `getNormal3d()` variants returns two or three values at the same time as an array.

**getNormalZ(length)**  
If *didCollide* is true, returns a position at a given distance along the surface normal vector. The `getNormal()` and `getNormal3d()` variants returns two or three values at the same time as an array.

**getNormal(length)**  
If *didCollide* is true, returns a position at a given distance along the surface normal vector. The `getNormal()` and `getNormal3d()` variants returns two or three values at the same time as an array.

**getNormal3d(length)**  
If *didCollide* is true, returns a position at a given distance along the surface normal vector. The `getNormal()` and `getNormal3d()` variants returns two or three values at the same time as an array.

**normalAngle**  
If *didCollide* is true, the read-only angle of the surface normal at the point of intersection, in radians.

**getReflectionX(length)**  
If *didCollide* is true, returns a position at a given distance along the reflection vector. The `getReflection()` and `getReflection3d()` variants return two or three values at the same time as an array.

**getReflectionY(length)**  
If *didCollide* is true, returns a position at a given distance along the reflection vector. The `getReflection()` and `getReflection3d()` variants return two or three values at the same time as an array.

**getReflectionz(length)**  
If *didCollide* is true, returns a position at a given distance along the reflection vector. The `getReflection()` and `getReflection3d()` variants return two or three values at the same time as an array.

**getReflection(length)**  
If *didCollide* is true, returns a position at a given distance along the reflection vector. The `getReflection()` and `getReflection3d()` variants return two or three values at the same time as an array.

**getReflection3d(length)**  
If *didCollide* is true, returns a position at a given distance along the reflection vector. The `getReflection()` and `getReflection3d()` variants return two or three values at the same time as an array.

**reflectionAngle**  
If *didCollide* is true, the read-only angle of the reflection at the point of intersection, in radians. This is only applicable for 2D checks.
