```js
const NewPlaceScreen = (props) => {
  const [titleValue, setTitleValue] = useState("");
  const [selectedImage, setselectedImage] = useState(null);

  const dispatch = useDispatch();

  const titleChangeHandler = (text) => {
    // you could add validation
    setTitleValue(text);
  };

  const onImageTaken = (image) => {
    setselectedImage(image);
  };

  const savePlaceHandler = async () => {
    console.log("before image", selectedImage);

    // try {
    //   const doc = await DocumentPicker.getDocumentAsync({
    //     multiple: true,
    //     type: "pdf",
    //   });
    //   console.log(doc);
    // } catch (error) {}

    try {
      const photo = {
        uri: selectedImage,
        type: "image/jpeg",
        name: "photo.jpg",
      };
      const formData = new FormData();
      formData.append("files", photo);
      formData.append("refId", "5eac55ad2ec4d8001723a0e1");
      formData.append("ref", "post");
      formData.append("field", "picture");
      const res = await axios({
        method: "POST",
        url: "https://mighty-temple-77019.herokuapp.com/upload",
        data: formData,
      });
      console.log(res);
    } catch (error) {
      console.log(error);
    }
    //dispatch(placesActions.addPlace(titleValue, selectedImage));
    props.navigation.goBack();
  };
  console.log("image", selectedImage);
  return (
    <ScrollView>
      <View style={styles.form}>
        <Text style={styles.label}>Title</Text>
        <TextInput
          style={styles.textInput}
          onChangeText={titleChangeHandler}
          value={titleValue}
        />
        <ImagePickerComponent onImageTaken={onImageTaken} />
        <LocationPicker />
        <Button title="Save Place" color="green" onPress={savePlaceHandler} />
      </View>
    </ScrollView>
  );
};

NewPlaceScreen.navigationOptions = {
  headerTitle: "Add Place",
};

const styles = StyleSheet.create({
  form: {
    margin: 30,
  },
  label: {
    fontSize: 18,
    marginBottom: 15,
  },
  textInput: {
    borderBottomColor: "#ccc",
    borderBottomWidth: 1,
    marginBottom: 15,
    paddingVertical: 4,
    paddingHorizontal: 2,
  },
});

export default NewPlaceScreen;

```