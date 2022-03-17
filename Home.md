# React Cheetsheet

1. [React Router](#react-router)
2. [Fetch API](#fetch-api)
3. 
 
## React Router 

```
<BrowserRouter>
  <Routes>
    {menuItems.map((menu: IMenuItem, index: number) => (
      <Route
        path={menu.url}
        element={<menu.component {...menu.otherProps} />}
        key={index}
      />
    ))}
  </Routes>
</BrowserRouter>
```

## Fetch API

```
const fetchEpisodes = async () => {
  const response = await fetch("https://api.sampleapis.com/avatar/episodes");
  const episodeList: IEpisode[] = await response.json();
};
```
