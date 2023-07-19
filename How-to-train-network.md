# Basic training

Network can be trained by yours code using `network-trainer/trainer.cpp`

First, include this file in code:
```c++
#include "trainer.cpp"
```

Next, you need to create instance of `network` class
```c++
network myNetwork;
```
Add layers using `add_layers` method. The only argument is vector<int> containing number of neurons for every layer (first is input layer, last is output layer). For example, for network with 2 input neurons, 1 output and one hidden layer with 3 neurons:
```c++
myNetwork.add_layers({2, 3, 1});
```
You can adjust learning step (default is 0.1):
```c++
myNetwork.learning_rate = 0.05;
```
Now, network is initiated. The most important step is training of that. It's done by train method.
First argument is vector<float> of example input, and second is vector<float> of expected output. It must have size of input and output layer respectively. Repeat it for every element in dataset many times.
```c++
myNetwork.train({0, 0}, {0});
myNetwork.train({0, 1}, {1});
myNetwork.train({1, 0}, {1});
myNetwork.train({1, 1}, {0});
```
Then, you can save network trained model (weights) for usage in JS application.
```c++
cout << get_network_json(); //will display network weights as json
```

## Example
That is example that trains model for XOR gate:
```c++
#include <iostream>
#include "trainer.cpp"
using namespace std;

int main() {
    network myNetwork;
    myNetwork.add_layers({2, 3, 1});
    myNetwork.learning_rate = 0.1;
   
    for(int i = 0; i < 500000; i++) {
        myNetwork.train({0, 0}, {0});
        myNetwork.train({0, 1}, {1});
        myNetwork.train({1, 0}, {1});
        myNetwork.train({1, 1}, {0});
    }

    cout << myNetwork.get_network_json() << "\n";
    return 0;
}
```
It will result with:
```
[[[],[]],[[5.825717,5.714464],[-4.548062,6.727876],[7.320435,-4.725989]],[[18.349030,-13.407712,-13.385520]]]
```

# Training for shape recognition

I prepared data set for recognition circles and crosses on 15x15px drawing (`network-trainer/examples/XO-recognizer`). It contains 110 circles and 110 crosses in structure: 225 pixels (0 for white, 1 for black, separated with space), and expected output - `1 0` for circle and `0 1` for cross. For example:
```
0 0 0 0 0 0 0 0 0 0 0 0 0 0 0
0 0 0 1 1 0 0 0 0 0 0 0 0 1 0
0 0 0 0 1 0 0 0 0 0 0 0 0 1 0
0 0 0 0 1 1 0 0 0 0 0 0 1 0 0
0 0 0 0 0 1 0 0 0 0 0 1 0 0 0
0 0 0 0 0 0 1 0 0 0 1 0 0 0 0
0 0 0 0 0 0 1 1 0 1 0 0 0 0 0
0 0 0 0 0 0 0 0 1 0 0 0 0 0 0
0 0 0 0 0 0 1 1 0 1 0 0 0 0 0
0 0 0 0 0 1 0 0 0 1 1 0 0 0 0
0 0 0 0 0 1 0 0 0 0 1 1 0 0 0
0 0 0 1 1 0 0 0 0 0 0 1 0 0 0
0 0 0 1 0 0 0 0 0 0 0 0 0 0 0
0 0 0 0 0 0 0 0 0 0 0 0 0 0 0
0 0 0 0 0 0 0 0 0 0 0 0 0 0 0
0 1
```

 We need to load it to vector:
```c++
vector <vector <float>> inputs;
vector <vector <float>> outputs;
vector <float> input = vector <float>(225);
vector <float> output = vector <float>(2);

for(int i = 0; i < 220; i++) { //for every input-output pair
    for(int j = 0; j < 225; j++) //for every pixel
        cin >> input[j];
    inputs.push_back(input);
    for(int j = 0; j < 2; j++) //for every expected output
        cin >> output[j];
    outputs.push_back(output);
}
```
I decided to make 2 hidden layers, with 225 and 100 neurons.

```c++
network myNetwork;
myNetwork.add_layers({225, 225, 100, 2});
myNetwork.learning_rate = 0.4;
```

Training step:
```c+
for(int j = 0; j < 218; j++)
    myNetwork.train(inputs[j], outputs[j]);
```
I don't train on two last sets, to check if network is trained.

For print status of training, I predict values of that sets:
```c++            
predicted = myNetwork.predict(inputs[218]);
cout << "\npredicted: " <<  predicted[0] << "\texpected: " << outputs[218][0] << "\tloss: " << abs(outputs[218][0] - predicted[0]);
cout << "\npredicted: " <<  predicted[1] << "\texpected: " << outputs[218][1] << "\tloss: " << abs(outputs[218][1] - predicted[1]);
predicted = myNetwork.predict(inputs[219]);
cout << "\npredicted: " <<  predicted[0] << "\texpected: " << outputs[219][0] << "\tloss: " << abs(outputs[219][0] - predicted[0]);
cout << "\npredicted: " <<  predicted[1] << "\texpected: " << outputs[219][1] << "\tloss: " << abs(outputs[219][1] - predicted[1]);
```
Loss is difference between valid and predicted value.

After training, we need to save model. The best way to do it is write directly to .js file. `get_network_js_var(variable_name)` method returns json as JavaScript variable with string, for further decode in format:
```js
let variable_name = 'weights in json';
```

```c++
fstream file;
file.open("model.js", ios::out);
file << myNetwork.get_network_js_var() << "\n";
file.close();
```

## Full example
(available in `network-trainer/examples/XO-recognizer`)

```c++
#include <iostream>
#include "trainer.cpp"
#include <fstream>
using namespace std;

int main() {
    fstream file;
    network myNetwork;
    myNetwork.add_layers({225, 225, 100, 2});
    myNetwork.learning_rate = 0.4;

    vector <vector <float>> inputs;
    vector <vector <float>> outputs;
    vector <float> input = vector <float>(225);
    vector <float> output = vector <float>(2);

    for(int i = 0; i < 220; i++) {
        for(int j = 0; j < 225; j++)
            cin >> input[j];
        inputs.push_back(input);
        for(int j = 0; j < 2; j++)
            cin >> output[j];
        outputs.push_back(output);
    }

    vector <float> predicted;

    for(int i = 0; i < 100000; i++) {
        for(int j = 0; j < 218; j++)
            myNetwork.train(inputs[j], outputs[j]);

        if(i % 10 == 0) { //print status every 10th iteration
            predicted = myNetwork.predict(inputs[218]);
            cout << "\npredicted: " <<  predicted[0] << "\texpected: " << outputs[218][0] << "\tloss: " << abs(outputs[218][0] - predicted[0]);
            cout << "\npredicted: " <<  predicted[1] << "\texpected: " << outputs[218][1] << "\tloss: " << abs(outputs[218][1] - predicted[1]);
            predicted = myNetwork.predict(inputs[219]);
            cout << "\npredicted: " <<  predicted[0] << "\texpected: " << outputs[219][0] << "\tloss: " << abs(outputs[219][0] - predicted[0]);
            cout << "\npredicted: " <<  predicted[1] << "\texpected: " << outputs[219][1] << "\tloss: " << abs(outputs[219][1] - predicted[1]);

        }

        if(i % 100 == 0) { //save status every 100th iteration
            file.open("model.js", ios::out);
            file << myNetwork.get_network_js_var() << "\n";
            file.close();
            cout << "\nSAVED\n";
        }        
    }
    return 0;
}
```

every 10th iteration will print current network status, based on prediction of two lasts sets (from outside of training pool)
```
predicted: 0.608553     expected: 0     loss: 0.608553
predicted: 0.885348     expected: 1     loss: 0.114652
predicted: 0.999473     expected: 1     loss: 0.000526965
predicted: 0.00393286   expected: 0     loss: 0.00393286
```

every 100th iteration will save current model to `model.js` file.

To run it, after compilation we can redirect `dataset.txt` to regular program input:
(sh)
```sh
./train < dataset.txt
```