The following summary only refers to Vue **3** and ~~not Vue **2**~~. 

If you are not familiar with reactivity at all, it is recommended to read the [Vue introduction](https://vuejs.org/guide/extras/reactivity-in-depth.html) first.

### Contents

* [1. Defining reactive variables](#1-defining-reactive-variables)
* [2. Comparison of ref() and reactive()](#2-comparison-of-ref-and-reactive)
* [3. Handling reactive variables](#3-handling-reactive-variables)
* [4. Readable vs. writeable reactive variables](#4-readable-vs-writeable-reactive-variables)
* [5. Deep vs. shallow reactive variables](#5-deep-vs-shallow-reactive-variables)
* [6. Type checking reactive variables](#6-type-checking-reactive-variables)
* [7. Getting the raw unreactive value of reactive variables](#7-get-the-raw-data-of-a-reactive-variable)
* [8. Watching reactive variables](#8-watching-reactive-variables)
* [9. Create customized reactive variables with customRef()](#9-create-customized-reactive-variables-with-customref)

## 1. Defining reactive variables

* To create reactive variables the `ref` resp. `reactive` function needs to be used.
* `reactive` is to make **objects** reactive. 
* `ref` is to make **primitive** types reactive (Number, String, Boolean, null, undefined). But `ref` **can** be used with **objects** as well.
* An **array** is an object !!


### reactive()
* Only works for **object types**  (Objects, Arrays, and collection types such as Map and Set). 
* Cannot hold **primitive types**  such as String, Number or Boolean.
* Creates a `Proxy` ([MDN Docs: Proxy](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Proxy)), which enables Vue to listen to all operations on the object, i.e. **getting** and **setting** properties, as well as **defining new** or **deleting existing** properties.
* **Mutation** methods on a reactive object work as well, as they are delegated to the underlying source object. Thus `array.pop` or `array.splice` etc. all work as expected while still triggering reactivity.

[reactive() source code](https://github.com/vuejs/core/blob/9c304bfe7942a20264235865b4bb5f6e53fdee0d/packages/reactivity/src/reactive.ts)

~~~ js 
// object
const obj = reactive({ foo: 100 });

// Read: Object access
let a = obj.foo; // 100

// Write
obj.foo = 200;    // triggers reactivity
~~~


### ref()
* Must to be used for **primitive types**. 
* Can be used with **object types** (and arrays etc.) as well.
* Returns a ref **object** with the property `value` to **get** or **set** the current state of the variable.
* This makes it possible to **reassign** the entire value of a `ref` while still triggering reactivity updates, which is not possible for `reactive` objects. 
  * Given a ref `obj = ref({ foo: 10})`, we can assign an entire new object to the ref triggering a reactivity update `obj.value = { bar: 20 }`.
  * With a reactive object `obj = reactive({ foo: 10})` there is no value property and we can only assign properties of the object but **not reassign the object itself**, as this would create a different reactive object.

[ref() source code](https://github.com/vuejs/core/blob/9c304bfe7942a20264235865b4bb5f6e53fdee0d/packages/reactivity/src/ref.ts)

~~~ js 
// primitive
const prim = ref(1);

// Read: Access via value property 
let a = prim;         // ref object
let b = prim.value;   // 1
prim.value = 2;      // triggers reactivity

// object
const obj = ref({ foo: 100 });

let c = obj.value.foo;  // 100
obj.value.foo = 200;     // triggers reactivity
~~~


### computed()
* a `computed` **is a `ref`** which lets you define a custom **getter** and optionally a **setter** as well.
* It is used to transform a reactive value (ref of reactive property), e.g. `ref.value.toUpperCase()`
* Whenever the reactive variable used within the getter is updated, the computed variable gets updated as well.
* It is also possible to combine multiple reactive variables whithin a getter. The computed variable then gets updated if **any** of its reactive variables is updated.
* The return value of a computed variable is cached and only updated if the underlying reactive variables change and lead to a new computed value. Thus the getter is not executed everytime the variable is accessed, but only if something has changed. This yields a performance benefit.
* As a `computed` is a `ref`, the following explanations for refs refer to computed as well.


~~~ js 
// primitive
const prename = ref('Peter');
const surname = ref('Miller');

// transforming computed
const capital = computed(() => prename.value.toUpperCase()); // updated whenever prename is updated

// compound computed
const fullname = computed(() => prename.value + ' ' + surname.value); // updated whenever prename OR surname is updated

// with setter
const fullnameSet = computed({
  get()
  {
    return prename.value + ' ' + surname.value;
  }
  set(newValue)
  {
    [prename.value, surname.value] = newValue.split(' ')
  }
});
~~~


## 2. Comparison of ref() and reactive()

A `ref` **can be understood** as a `reactive`, but with only a **single property `value`**.

While this is logically true, technically it is not. A `ref` is an object, that defines a reactive **getter** and **setter** for the single property `value`.

~~~ js 
ref = {
  get value() {
    // track reactivity
  }
  set value() {
    // trigger reactivity
  }
}
~~~

`ref` then uses `reactive` under the hood. If the assigned value ... 
* is a **primitive**, the value gets assigned right away
* is an **object**, the object is translated into a `reactive` proxy.

~~~ js 
const obj = ref({ foo: 20 });

isRef(obj);             // true
isReactive(obj.value);  // true !!!!!, object was translated into a reactive proxy

const prim = ref(20);

isRef(prim);            // true
isReactive(prim.value); // false
typeof(prim.value);     // "number"
~~~

### When to use

* Use `ref` for **primitive values**
* Use `reactive` for **object values** (including arrays)
* Use `ref` for **object values** (including arrays), when you want to be able to reassign the entire object (e.g. when loading data from the server).

## 3. Handling reactive variables

### Getting values

**reactive**
~~~ js 
// primitive
const prim = reactive('test');  // WARNING in dev mode; returns un-reactive variable "test"

// object
const obj = reactive({ foo: 100 });
let a = obj.foo; // 100

// array
const arr = reactive([1,2,3,4]);
let b = arr[0];  // 1
~~~

**ref**
~~~ js 
// primitive
const prim = ref('test');
let a = prim;           // ref object
let b = prim.value;     // "test"

// object
const obj = ref({ foo: 100 });
let c = obj.value.foo   // 100

// array
const arr = ref([1,2,3,4]);
let d = arr.value[0]    // 1
~~~

#### Destructuring

**reactive**
~~~ js 
// object
const obj = reactive({ foo: 100, nested: { test: 200 } });

// Read
const { foo, nested } = obj;

let a = foo;        // 100
let b = nested;     // Proxy { test: 200 } 
~~~

When desctructuring 
* **primitive values**, the value istelf and **no `ref`** is returned. Thus we **loose** reactivity!
* **object values**, a **`reactive`** proxy is returned. Thus we **maintain** reactivity!

In order to retrieve a reactive primitive, use to the `toRef` method:

~~~ js 
// object
const obj = reactive({ foo: 100, nested: { test: 200 } });

// Read
let foo = toRef(obj, 'foo')
let a = foo;            // ref object
let b = foo.value;      // 100

let nested = toRef(obj, 'nested')
let c = nested;         // ref object
let d = nested.value;   // Proxy { test: 200 } 
~~~

You can also translate **all** properties at the root level of an object to `ref`s with the `toRefs` function:

~~~ js 
// object
const obj = reactive({ foo: 100, nested: { test: 200 } });

// Read
let refs = toRefs(obj);   // { foo: ref(100), nested: ref({ test: 200 }) }

const { foo, nested } = toRefs(obj);
let a = foo;            // ref object
let b = foo.value;      // 100
let c = nested;         // ref object
let d = nested.value;   // Proxy { test: 200 } 
~~~

### Setting values

**reactive**
~~~ js 
// object
const obj = reactive({ foo: 100, nested: { test: 200 } });
obj.foo = 100;                // will NOT trigger reactivity, as the value did not change
obj.nested = { test: 200 };   // triggers reactivity, as both objects are the same by content, but not identical ===

obj.foo = 200;                // triggers reactivity
obj.nested.test = 300;        // triggers reactivity
obj.newprop = 400;            // triggers reactivity

// array
const arr = reactive([1,2,3,4]);
arr[0] = 10;                  // triggers reactivity
arr[5] = 15;                  // triggers reactivity
~~~

**ref**
~~~ js 
// primitive
const prim = ref('test');
prim.value = 'other';         // triggers reactivity

// object
const obj = reactive({ foo: 100, nested: { test: 200 } });
obj.value.foo = 200;          // triggers reactivity
obj.value.nested.test = 300;  // triggers reactivity
obj.value.newprop = 400;      // triggers reactivity
obj.value = { one: 1 }        // triggers reactivity, reassignment of entirely new object

// array
const arr = ref([1,2,3,4]);
arr.value[0] = 10;            // triggers reactivity
~~~

#### Automatic unwrapping

**Assigning a ref to a reactive object**

> Refs assigned to an object will get unwrapped

~~~ js 
const obj = reactive({ foo: 100 });
const prim = ref(10);

obj.test = prim;          // ref will get unwrapped

let a = obj.test;         // 10
let b = obj.test.value;   // undefined
~~~

**Assigning a ref to a reactive array**

> This is an exception. Array values are **not** unwrapped !!

~~~ js 
const arr = reactive([1,2,3]);
const prim = ref(10);

arr[0] = prim;          // ref will NOT get unwrapped

let a = arr[0];         // ref(10) !!!!!!!
let b = arr[0].value;   // 10
~~~


### Mutating objects

Mutations only refer to **objects**, providing mutation methods.

**reactive**
~~~ js 
// object
const obj = reactive({ foo: 100 });
// array
const arr = reactive([1,2,3,4]);

// Write
arr.push(20);                       // triggers reactivity, mutating methods work as well
arr.splice(1,1,'new');              // triggers reactivity
Object.assign(obj, {'test': 10});   // triggers reactivity
~~~

As objects are translated to `reactive`s by `ref`, the above works exactly the same for `refs`. You only have to address the `value` property.

**ref**
~~~ js 
// object
const obj = ref({ foo: 100 });
// array
const arr = ref([1,2,3,4]);

// Write
arr.value.push(20);                       // triggers reactivity, mutating methods work as well
arr.value.splice(1,1,'new');              // triggers reactivity
Object.assign(obj.value, {'test': 10});   // triggers reactivity
~~~

## 4. Readable vs. writeable reactive variables

By default `reactive` objects and `ref`s are **readable** and **writable**. But for both objects, alternatives exist to make them **readonly**.

**reactive**

For reactive objects use the `readonly` function. You can either create an entirely new readonly object, or make a readonly clone of an existing reactive object. Clone means, that the readonly version is still attached to the original reactive, maintaining the same state, but providing only read access.

~~~ js 
// original
const obj = reactive({ foo: 100 });
 // readonly clone of obj, mirrors changes made to obj
const clone = readonly(obj);

// readonly from source object
const only = readonly({ foo: 100 });

// Write
clone.foo = 200;    // no effect, will trigger WARNING !!
only.foo = 200;     // no effect, will trigger WARNING !!

obj.foo = 200;
let a = clone.foo;  // 200
~~~

**ref**

For ref objects use the `computed` function with passing a getter only. A computed always needs to be based on an existing ref (or reactive).

~~~ js 
// original
const obj = ref({ foo: 100 });
// readonly clone of obj, mirrors changes made to obj
const clone = computed(() => obj);  

// Write
clone.foo = 200;    // no effect, will trigger WARNING !!

obj.foo = 200;
let a = clone.foo;  // 200
~~~


## 5. Deep vs. shallow reactive variables

By default `reactive` objects and `ref`s are **deep** in their reactivity. 

I.e. `obj.foo = 10` and `obj.nested.foo = 10` will both trigger an update.

But for both objects, **shallow** alternatives exist. **Shallow** reactive objects are **not deep** in their reactivity, but only trigger reactivity at their **root** level. 

I.e. `obj.foo = 10` will trigger an update while `obj.nested.foo = 10` will **not** trigger an update.

### reactive vs. shallowReactive

~~~ js 
const obj = reactive({ foo: 100, nested: { test: 200 } });
const shallow = shallowReactive({ foo: 100, nested: { test: 200 } });


obj.foo = 200;              // triggers reactivity
obj.nested.test = 300;      // triggers reactivity

shallow.foo = 200;          // triggers reactivity
shallow.nested.test = 300;  // will NOT trigger reactivity !!
~~~

### ref vs. shallowRef

A `shallowRef` basically yields, that it only triggers reactivity in case an entire new value is assigned, while mutating any properties of the existing value will **not** trigger any reactivity.

~~~ js 
const obj = ref({ foo: 100, nested: { test: 200 } });
const shallow = shallowRef({ foo: 100, nested: { test: 200 } });

obj.value.foo = 200;                // triggers reactivity
obj.value.nested.test = 300;        // triggers reactivity
obj.value = { other: 'test' };      // triggers reactivity

shallow.value.foo = 200;            // will NOT trigger reactivity !!
shallow.value.nested.test = 300;    // will NOT trigger reactivity !!
shallow.value = { other: 'test' };  // triggers reactivity
~~~

A ref holding a **primtive** value could be understood as shallow, because there cannot be any nested values. But this is **not** entirely true. Because we are able to **reassign** the entire value of a ref, there might be an object getting assigned later in its lifecycle which then provides either deep or shallow reactivity.

~~~ js 
const obj = ref(1);
const shallow = shallowRef(1);

obj.value = { other: 'test' };      // triggers reactivity
obj.value.other = 300;              // triggers reactivity

shallow.value = { other: 'test' };  // triggers reactivity
shallow.value.other = 300;          // will NOT trigger reactivity !!
~~~

## 6. Type checking reactive variables

Vue offers a variety of utility functions to check the type and state of reactive variables.

|                   | **isRef()** | **isReactive()** |  **isReadonly()** |  **isProxy()** |  **isShallow()** | 
| ----------------- |-------------|------------------|-------------------|----------------|------------------|
| `ref`             | **true**    | false            | false             | false          | false            |
| `shallowRef`      | **true**    | false            | false             | false          | **true**         |
| `reactive`        | false       | **true**         | false             | **true**       | false            |
| `shallowReactive` | false       | **true**         | false             | **true**       | **true**         |
| `readonly`        | false       | false            | **true**          | **true**       | false            |
| `shallowReadonly` | false       | false            | **true**          | **true**       | **true**         |
| `computed`        | **true**    | false            | **true**          | false          | false            |
| `computed` (with setter)   | **true**    | false            | false            | false          | false            |

The undocumented **isShallow** function (available as of Vue version > "3.2.23") returns `true` for all shallow reactives `shallowReactive`, `shallowReadonly` **and** `shallowRef`.


## 7. Get the raw data of a reactive variable

**toRaw()**
* unwraps a `reactive` object.
* **Beware**: the return value is not a **clone** of but a **reference** to the raw value. Thus changes made to **raw** object will lead to changes in the **reactive** object.
* if passed value is not a `reactive`, the value gets instantly returned.

**unref()**
* unwraps a `ref` object.
* shortcut for `isRef(val) ? val.value : val`. Will unwrap a `ref` and not a `reactive` object.

As described above the value of a `ref` could be a `reactive` proxy. To finally get the raw value of a reactive variable no matter if it is a `ref` or `reactive`, you need the following function.

~~~ js 
function rawValue(value){
    // if value is a ref => get its "value"
    value = isRef(value) ? unref(value) : value; 
    // if value is a reactive proxy => get its underlying source
    // As the "value" of a ref could be a reactive proxy, we have to check the ref's value again
    return isProxy(value) ? toRaw(value) : value; ≈
}
~~~

But as both `unref` and `toRaw` return the initial value, if the passed value is no `ref` resp. `reactive` proxy, we can shortcut this function to:

~~~ js 
function rawValue(value){
    return toRaw(unref(value));
}
~~~

> Beware: the returned value is **not reactive** anymore. You cannot watch a rawValue for updates. E.g. if you debug a rawValue in a Vue template, it will not update, but always show its initial value.

## 8. Watching reactive variables

While reactive variables are not to be used to execute any application logic (as variables they should return a value), watchers are there to execute application logic, everytime a reactive variable was updated. E.g. Vue's rendering logic is based on watchers to re-render HTML when a reactive variable was updated.

### watch()

The watch function provides us with a fine grained control of which updates we want to participate in. With the watch function you can watch reactivity updates of **refs and reactives**.

* The **first argument** of the watcher function is the watcher's source. The source can be one of the following:
  * a `ref`
  * a `reactive`
  * a getter function that returns a value. This is basically the same as a `computed`, but only defined as a watcher source.
  * ...or an array combining any of the above.
* The **second argument** is a callback function executed, when a reactivity update is triggered.
* The **third argument** is an options object, to define flags that effect the watcher's behavior.

As described above, with `ref` vs. `shallowRef` resp.  `reactive` vs. `shallowReactive` we have the option to define the depth of reactivity that is **triggered** for a variable. `watch` on the other side lets us define, which depth of reactivity we want to **listen to**.

#### shallow vs. deep watchers

By default `watch` will only watch for **shallow** updates. But if we add the **deep** flag to the options object, the watcher will listen to **deep** updates.

**reactive** 

~~~ js 
const obj = reactive({ foo: 100, nested: { test: 200 } });

// shallow watcher
watch(obj, () => console.log('shallow update'));
// deep watcher
watch(obj, () => console.log('deep update'), { deep:true });


obj.foo = 200;              // triggers "shallow update" and "deep update"
obj.nested.test = 300;      // triggers only "deep update" !!
~~~

Of course, if the reactive is shallow itself, it will not **trigger** deep updates and thus we cannot **listen** to them.

~~~ js 
const obj = shallowReactive({ foo: 100, nested: { test: 200 } });

// shallow watcher
watch(obj, () => console.log('shallow update'));
// deep watcher
watch(obj, () => console.log('deep update'), { deep:true });


obj.foo = 200;              // triggers "shallow update" and "deep update"
obj.nested.test = 300;      // DOES NOT trigger reactivity updates !!
~~~

**ref** 

~~~ js 
const obj = ref({ foo: 100, nested: { test: 200 } });

// shallow watcher
watch(obj, () => console.log('shallow update'));
// deep watcher
watch(obj, () => console.log('deep update'), { deep:true });


obj.value.foo = 200;              // triggers only "deep update" !!
obj.value.nested.test = 300;      // triggers only "deep update" !!
obj.value = { other: 'test' };    // triggers "shallow update" and "deep update"
~~~

For refs holding an **object** and not a **primitive** we could also watch the **value** property directly. In this case the behavior is exactly the same as watching a `reactive` (because under the hood, `ref` transforms the object into a `reactive`).

~~~ js 
const obj = ref({ foo: 100, nested: { test: 200 } });

// shallow watcher
watch(obj.value, () => console.log('shallow update')); // watching obj.value and NOT obj
// deep watcher
watch(obj.value, () => console.log('deep update'), { deep:true });


obj.value.foo = 200;              // triggers "shallow update" and "deep update"
obj.value.nested.test = 300;      // triggers only "deep update" !!
obj.value = { other: 'test' };    // DOES NOT trigger reactivity updates, as we are watching the value object and NOT the ref itself !!
~~~

#### lazy vs. immediate watchers

By default a watcher is **lazy**. This means it will **only** trigger for **updates**, but not for the **initial** value. But if we add the **immediate** flag to the options object, the watcher will trigger immediately for the **initial value *and* for updates**. 

~~~ js 
const obj = reactive({ foo: 100 });
let lazy = 1;
let immediate = 1;

// lazy watcher
watch(obj, () => { console.log('lazy update ' + lazy); lazy++ });
// immediate watcher
watch(obj, () => { console.log('immediate update' + immediate); immediate++}, { immediate:true }); // triggers "immediate update 1"

obj.foo = 200; // triggers "lazy update 1" and "immediate update 2"
~~~

#### stopping a watcher

The watcher function returns a **StopHandle**. A StopHandle is a function, that when executed will stop the watcher.

~~~ js 
const obj = reactive({ foo: 100 });

// watcher
const stop = watch(obj, () => console.log('update'));

obj.foo = 200;  // triggers "update"
stop();
obj.foo = 300;  // DOES NOT trigger "update"
~~~

### watchEffect()

* `watchEffect` is the raw addition to `watch`. It provides less fine grained control over what to listen to.
* `watchEffect` is always **deep** (unless watching a shallow reactive object) and always **immediate**. 
* `watchEffect` is like **computed** as it operates on a function, which could contain a single or multiple reactive variables that should be watched. 

~~~ js 
const obj = reactive({ foo: 100, nested: { test: 200 } });

// watcher
watchEffect(() => console.log('update', obj));

// triggers 'update' immediately with obj.foo = 100

obj.foo = 200; // triggers 'update' with obj.foo = 200
~~~

Thus watchEffect can be understood as `watch` with **deep** and **immediate** flag being set.

~~~ js 
const obj = reactive({ foo: 100, nested: { test: 200 } });

// watcher
watchEffect(() => console.log('update', obj));

// is the same as
watch(obj, () => console.log('update', obj), { deep: true, immediate: true });
~~~

## 9. Create customized reactive variables with customRef()

Creates a customized ref with explicit control over its dependency tracking and updates triggering.
* `customRef()` expects a factory function, which receives `track` and `trigger` functions as arguments and should return an object with `get` and `set` methods.

In general, `track()` should be called inside `get()`, and `trigger()` should be called inside `set()`. However, you have full control over when they should be called, or whether they should be called at all.

**Example:** Creating a debounced ref

~~~ js 
import { customRef } from 'vue'

export function useDebouncedRef(value, delay = 200) {
  let timeout
  return customRef((track, trigger) => {
    return {
      get() {
        track()
        return value
      },
      set(newValue) {
        clearTimeout(timeout)
        timeout = setTimeout(() => {
          value = newValue
          trigger()
        }, delay)
      }
    }
  })
}
~~~~

----

#### Further read

* [What is Reactivity? (Vue docs)](https://vuejs.org/guide/extras/reactivity-in-depth.html)
* [Reactivity Fundamentals (Vue docs)](https://vuejs.org/guide/essentials/reactivity-fundamentals.html#reactive-proxy-vs-original)
* [Computed properties (Vue docs)](https://vuejs.org/guide/essentials/computed.html)
* [Reactivity core (Vue Api)](https://vuejs.org/api/reactivity-core.html)
* [Reactivity advanced (Vue Api)](https://vuejs.org/api/reactivity-advanced.html)
* [Reactivity utilities (Vue Api)](https://vuejs.org/api/reactivity-utilities.html)