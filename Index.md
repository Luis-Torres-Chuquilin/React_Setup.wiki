Package: Router , Add - Switch!!!

import { Home, Organizaciones, Media, Cafes, MinkaPiru, Mapas } from "./pages";
// import MinkaPiru from "./pages/Organizations/MinkaPiru";
import Pruebas from "./pages/Pruebas";
import { BrowserRouter as Router, Switch, Route } from "react-router-dom";
import GlobalStyle from "./styled/globalStyles";
import { Hero, Navbar } from "./components";

function App() {
  return (
    <Router>
      <GlobalStyle />
      <Navbar />
      <Switch>
        <Route exact path="/" component={Home} />
        <Route exact path="/organizaciones" component={Organizaciones} />
        <Route exact path="/media" component={Media} />
        <Route exact path="/mapas" component={Mapas} />
        <Route exact path="/cafes" component={Cafes} />
        <Route exact path="/organizaciones/minkapiru" component={MinkaPiru} />
        <Route exact path="/pruebas" component={Pruebas} />
      </Switch>
    </Router>
  );
}

export default App;