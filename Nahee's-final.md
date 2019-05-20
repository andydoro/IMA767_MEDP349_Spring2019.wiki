![](https://s3.ap-northeast-2.amazonaws.com/lapses/naheeimages/proto.png)

videos:
1) control page : [https://youtu.be/ThK4CshL6LE](https://youtu.be/ThK4CshL6LE)
2) working displays : [https://youtu.be/_IocpaKLLVA](https://youtu.be/_IocpaKLLVA)
3) on user : [https://youtu.be/iwJHnCNuKW4](https://youtu.be/iwJHnCNuKW4)

**What still needs to be done?**

I need to attach boob screens to the bra shape garment using thread. Also I want to add more sliders to change various parameters connected to boob shapes.

**What worked well?**

The connection between the interface on the phone and the raspberry pis worked well. Pis got the value changing signal immediately and show the result as changed shaped boobs. Also I think the overall visual aesthetic(color) works well. 

**What didn't work well? What you would do differently?**

I want to implement this using GPIO pin in Raspberry pi. But i kept breaking pis(2) since they are more sensitive than my expectation(expectation from the experience with Arduino). I finally decided  to just use touch sensor in my iPhone. iPhone’s sensors were so reliable but after building this with those sensors i realized that i’m more into giving people more ‘physical / tangible’ feeling when they use my device. 

**Future directions**

So my final goal for the future is learning how to use GPIO pins in Raspberry Pi more stably and then finally building more ‘physical’ controller module for changing the boobs’ shapes. And I also want to explore the possibility of engaging touch sensors on the display like Dan(the guest critic) suggested me on the critic day. I plan to move this electronic boobs project to more performative context - with some personal/fictional narratives related to women’s body image towards themselves. 

```javascript

/* server.js */

const express = require('express');
const bodyParser = require('body-parser');
const mongoose = require('mongoose');
const cors = require('cors');
const http = require("http");
const socketIo = require('socket.io');

var corsOptions = {
  origin: '*',
  optionsSuccessStatus: 200 // some legacy browsers (IE11, various SmartTVs) choke on 204 
}

const app = express();
const port = process.env.PORT ||  4000;

const server = http.createServer(app);
const io = socketIo(server);

app.use(bodyParser.urlencoded({extended:true}));
app.use(bodyParser.json());

io.on("connection", socket => {
    console.log("New client connected");
    socket.on("shape", (data)=>{
       console.log("incommming", data);
       socket.broadcast.emit("outgoing shape", {shape: data});
    });
    socket.on("val1", (data)=>{
       console.log("incommming val1", data);
       socket.broadcast.emit("outgoing val1", {value: data});
    });
    socket.on("val2", (data)=>{
       console.log("incommming val2", data);
       socket.broadcast.emit("outgoing val2", {value: data});
    });
    socket.on("val3", (data)=>{
       console.log("incommming val3", data);
       socket.broadcast.emit("outgoing val3", {value: data});
    });
    socket.on("disconnect", () => console.log("Client disconnected"));
});


var db = mongoose.connection;
db.on('error', console.error);
db.once('open', function(){
	console.log("connected to mongod server");
});

mongoose.connect('mongodb://127.0.0.1:27017/test', { autoIndex: false });

app.use(cors(corsOptions));
app.use([require('./routes/index')])

server.listen(port, () => console.log(`lllllListening on port ${port}`));



```

```javascript

/* client/src/App.js */

import React, { Component , Fragment} from 'react';
import ReactDOM from 'react-dom'
import {
  BrowserRouter as Router,
  Switch,
  Route,
  Redirect,
  Link
} from 'react-router-dom';
import './App.css';

import createClass from 'create-react-class';

import Game from './components/Game';

import openSocket from 'socket.io-client';

import { Stage, Layer, Rect, Text, Circle, Ellipse } from 'react-konva';
import Konva from 'konva';

const socket = openSocket('http://142.93.61.73:4000', {transports: ['websocket']});

var counter = 0;

class ColoredEllipse extends React.Component {
  state = {
    color: '#ffc799'
  };
  handleClick = () => {
    this.setState({
      color: Konva.Util.getRandomColor()
    });
  };
  render() {
    return (
      <Ellipse
        x={window.innerWidth/2}
        y={window.innerHeight/2}
        radiusX= {this.props.radius}
        radiusY= {this.props.radius*0.8}
        fill={this.state.color}
      />
    );
  }
}

class ColoredCircle extends React.Component {
  state = {
    color: '#755a48',
  };
  handleClick = () => {
    this.setState({
      color: Konva.Util.getRandomColor()
    });
  };
  render() {
    return (
      <Circle
        x={window.innerWidth/2}
        y={window.innerHeight/2}
        radius= {this.props.radius}
        fill={this.state.color}
      />
    );
  }
}

class ColoredCircleSmall extends React.Component {
  state = {
    color: '#604a3a',
  };
  handleClick = () => {
    this.setState({
      color: Konva.Util.getRandomColor()
    });
  };
  render() {
    return (
      <Circle
        x={window.innerWidth/2}
        y={window.innerHeight/2}
        radius= {this.props.radius}
        fill={this.state.color}
      />
    );
  }
}

var App = createClass({
  getInitialState: function () {
    return { 
      circle1Radius:50,
      circle2Radius:50,
      circle3Radius:50,
     };
  },

  componentDidMount: function(){
    var myThis = this;
    socket.on('outgoing val1', function (data) {
      myThis.setState({
        circle1Radius:data.value.value
      });
    });
    socket.on('outgoing val2', function (data) {
      myThis.setState({
        circle2Radius:data.value.value
      });
    });
    socket.on('outgoing val3', function (data) {
      myThis.setState({
        circle3Radius:data.value.value
      });
    });
  },

  setCircle1: function(r){
    this.setState({
      circle1Radius:r
    });
  },

  setCircle2: function(r){
    this.setState({
      circle2Radius:r
    });
  },

  setCircle3: function(r){
    this.setState({
      circle3Radius:r
    });
  },

  mapRange: function(value, low1, high1, low2, high2) {
    return low2 + (high2 - low2) * (value - low1) / (high1 - low1);
  },

  render: function () {
    var myThis = this;
    return (
      <Router>
        <div id="app" className="App">
          <Fragment>
              <Switch>
              <Route exact path="/" exact render={() => (
                <div className="main_div" style={{width:"100%", height:"100%"}}> 
                  <Stage width={window.innerWidth} height={window.innerHeight}>
                  <Layer>
                    <ColoredEllipse radius={this.mapRange(this.state.circle1Radius, 0, 100, 0, window.innerWidth/2) } />
                    <ColoredCircle radius={this.mapRange(this.state.circle2Radius, 0, 100, 0, window.innerWidth/9) } />
                    <ColoredCircleSmall radius={this.mapRange(this.state.circle3Radius, 0, 100, 0, window.innerWidth/25) } />
                  </Layer>
                </Stage>
                </div>
                )} />
              <Route exact path="/control" exact render={() => (

                  <div className="main_div" style={{width:"100%", height:"100%"}}>
                  <Game 
                  setCircle1={this.setCircle1} 
                  setCircle2={this.setCircle2} 
                  setCircle3={this.setCircle3} ></Game>
                  </div>
                )} />

              </Switch>
            </Fragment>
          </div>
        </Router>
      
      )
  }

});


export default App;

```