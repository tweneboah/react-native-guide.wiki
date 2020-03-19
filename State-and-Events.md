# TextInput 
* It takes onTextChange() function to update the text input

# Button

* This takes any function you want to run

# Outputting List of data


```js

const App = () => {
  const [enterGoal, setenterGoal] = useState("Yes");
  const [courseGoals, setCourseGoals] = useState([]);

  const goalInputHandler = (text) => {
    setenterGoal(text);
  };

  const addGoalHandler = () => {
    setCourseGoals((prevState) => {
      return [...prevState, enterGoal];
    });
  };
  console.log(courseGoals);
  return (
    <View>
      <View style={styles.container}>
        <View>
          <TextInput
            style={styles.input}
            placeholder="Enter Goal"
            onChangeText={goalInputHandler}
            multiline={true}
            value={enterGoal}
          />
        </View>
        <View>
          <Button title="Add Goal" onPress={addGoalHandler} />
        </View>
      </View>
      {/* <View>
        <Text>{enterGoal}</Text>
        {list.map(() => {
          <View>
            <Text>YES</Text>
          </View>;
        })}
      </View> */}
    </View>
  );
};

export default App;

const styles = StyleSheet.create({
  container: {
    backgroundColor: "#fff",
    alignItems: "center",
    justifyContent: "center",
    flexDirection: "row",
    marginTop: 50
  },
  input: {
    borderWidth: 1,
    padding: 2,
    width: 200
  }
});

```
# Outputting List of data
