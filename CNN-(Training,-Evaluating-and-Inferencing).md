You can easily select between various CNN implementations or create your own, with the CNN simple builder.

_Note_: BlastML will continue to add pre-made CNN

### Select between various pre-made CNN:
BlastML contains 3 CNN, a very simple (demo) CNN, ResNet18 and VGG16 implemented using the CNN builder.
1. Simple
2. VGG16
3. ResNet18

Once a BlastML() instance has been created, you can access these CNN using:
```
net.simple()
net.vgg16()
net.resnet18()
```

### Training your dataset
Training is easy! we first compile our cnn and then call **.train()**, if we want to evaluate our network, chain it with **.evaluate()** method.

_Note_: your project should already be ready at this point.<br/>
_Note_: Evaluation gives overall estimation on your dataset.

```
net.simple().compile().train().evaluate()
```

```
net.vgg16().compile().train().evaluate()
```

```
net.resnet18().compile().train().evaluate()
```

### CNN Builder
This is a demo of a simple CNN using the CNN builder.
Here you can chain many layers, pooling, dropput and many more methods together to create your own cnn!
at the end we just chain the **.train()** and . **.evaluate()** methods to quickly train and test the custom cnn.

```
net.create()\
.add_2d(filters=32, kernel=(3, 3), activation="relu", padding='same', input_shape=(net.config.get_width(), net.config.get_height(), net.config.get_channels()))\
.add_2d(filters=32, kernel=(3, 3), activation='relu')\
.add_max_pooling()\
.add_dropout()\
.add_basic_block()\
.add_basic_block()\
.add_flatten()\
.add_dense(size=512, activation='relu', name="layer_features")\
.add_dense(size=cfg.get_num_classes(), activation='softmax', name="layer_classes")\
.show_model_summary()\
.compile()\
.train()\
.evaluate()
```