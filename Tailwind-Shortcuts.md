
## Text
```
font-sans font-serif font-mono
text-xs text-sm text-base text-lg text-xl text-xl text-2xl text-9xl
italic not-italic
font-thin font-extralight font-light font-normal font-medium font-semibold font-bold font-extrabold font-black
```

#### Letter Spacing
```
tracking-tighter tracking-tight tracking-normal tracking-wide tracking-wider tracking-widest
```

## Borders
```
rounded-none rounded-sm rounded rounded-md rounded-lg rounded-xl rounded-2xl rounded-3xl rounded-full
border-0 border-2 border-4 border-8 border border-x-n
border-red-100
rounded-t-lg rounded-r-lg rounded-b-lg rounded-l-lg
```


## Shadow
```
shadow-sm shadow shaodw-md shadow-lg shadow-xl shadow-2xl shadow-inner shadow-none
shadow-black shadow-white shadow-indigo-300
```

## Actions

Actions performed on objects

#### Hover

```
<button class="bg-sky-500 hover:bg-sky-700">
  Save changes
</button>
```

#### Active & Focus

```
<button class="bg-violet-500 active:bg-violet-700 focus:outline-none focus:ring focus:ring-violet-300">
  Save changes
</button>
```

#### From States

required, invalid, disabled
```
<form>
  <label class="block">
    <span class="block text-sm font-medium text-slate-700">Username</span>
    <!-- Using form state modifiers, the classes can be identical for every input -->
    <input type="text" value="tbone" disabled class="mt-1 block w-full px-3 py-2 bg-white border border-slate-300 rounded-md text-sm shadow-sm placeholder-slate-400
      focus:outline-none focus:border-sky-500 focus:ring-1 focus:ring-sky-500
      disabled:bg-slate-50 disabled:text-slate-500 disabled:border-slate-200 disabled:shadow-none
      invalid:border-pink-500 invalid:text-pink-600
      focus:invalid:border-pink-500 focus:invalid:ring-pink-500
    "/>
  </label>
  <!-- ... -->
</form>
```


