# We use ImagePicker to open camera

```js
// import React from "react";
// import { View, Text, Button, StyleSheet, Image, Alert } from "react-native";
// import * as ImagePicker from "expo-image-picker";
// import * as Permissions from "expo-permissions";
// const ImgePicker = () => {
//   const verifyPersmissions = async () => {
//     const results = await Permissions.getAsync(
//       Permissions.CAMERA,
//       Permissions.CAMERA_ROLL
//     );
//     if (results.status !== "granted") {
//       Alert.alert("Insufficient, Grant Persmission", [{ text: "Okay" }]);
//       return false;
//     }

//     return true;
//   };
//   const takeImageHandler = async () => {
//     const hasPermissions = await verifyPersmissions();
//     if (!hasPermissions) {
//       return;
//     }
//     //here you can also open gallery
//     ImagePicker.launchCameraAsync(); //On android this automatically opens the camera but on ios, it's not, it requires permission.

//     //COnfigure permission
//   };
//   return (
//     <View style={styles.imagePicker}>
//       <View style={styles.imagePreview}>
//         <Text>No image picked</Text>
//         <Image style={styles.image} />
//       </View>
//       <Button title="Take Image" color="red" onPress={takeImageHandler} />
//     </View>
//   );
// };

// const styles = StyleSheet.create({
//   imagePicker: {},
//   imagePreview: {},
//   image: {},
// });
// export default ImgePicker;

import React, { useState } from "react";
import { View, Button, Image, Text, StyleSheet, Alert } from "react-native";
import * as ImagePicker from "expo-image-picker";
import * as Permissions from "expo-permissions";

import Colors from "../constants/Colors";
import axios from "axios";

// const ImgPicker = (props) => {
//   const [image, setimage] = useState("");

//   const verifyPermissions = async () => {
//     const result = await Permissions.askAsync(
//       Permissions.CAMERA_ROLL,
//       Permissions.CAMERA
//     );
//     if (result.status !== "granted") {
//       Alert.alert(
//         "Insufficient permissions!",
//         "You need to grant camera permissions to use this app.",
//         [{ text: "Okay" }]
//       );
//       return false;
//     }
//     return true;
//   };

//   const takeImageHandler = async () => {
//     const hasPermission = await verifyPermissions();
//     if (!hasPermission) {
//       return;
//     }
//     //you can pass other options to the async func
//     const imgResult = await ImagePicker.launchCameraAsync({
//       allowsEditing: true,
//     });
//     setimage(imgResult.url);
//     console.log("img res", imgResult);
//   };

//   return (
//     <View style={styles.imagePicker}>
//       <View style={styles.imagePreview}>
//         {image ? (
//           <Text>No image picked yet.</Text>
//         ) : (
//           <Image style={styles.image} source={{ uri: image }} />
//         )}
//       </View>
//       <Button
//         title="Take Image"
//         color={Colors.primary}
//         onPress={takeImageHandler}
//       />
//     </View>
//   );
// };

const ImgPicker = (props) => {
  const [pickedImage, setPickedImage] = useState();

  const verifyPermissions = async () => {
    const result = await Permissions.askAsync(Permissions.CAMERA_ROLL);
    if (result.status !== "granted") {
      Alert.alert(
        "Insufficient permissions!",
        "You need to grant camera permissions to use this app.",
        [{ text: "Okay" }]
      );
      return false;
    }
    return true;
  };

  const takeImageHandler = async () => {
    const hasPermission = await verifyPermissions();
    if (!hasPermission) {
      return;
    }
    const image = await ImagePicker.launchCameraAsync({
      allowsEditing: true,
      aspect: [16, 9],
      quality: 0.5,
    });

    setPickedImage(image.uri);
  };

  return (
    <View style={styles.imagePicker}>
      <View style={styles.imagePreview}>
        {!pickedImage ? (
          <Text>No image picked yet.</Text>
        ) : (
          <Image style={styles.image} source={{ uri: pickedImage }} />
        )}
      </View>
      <Button
        title="Take Image"
        color={Colors.primary}
        onPress={takeImageHandler}
      />
    </View>
  );
};

const styles = StyleSheet.create({
  imagePicker: {
    alignItems: "center",
  },
  imagePreview: {
    width: "100%",
    height: 200,
    marginBottom: 10,
    justifyContent: "center",
    alignItems: "center",
    borderColor: "#ccc",
    borderWidth: 1,
  },
  image: {
    width: "100%",
    height: "100%",
  },
});

export default ImgPicker;

```