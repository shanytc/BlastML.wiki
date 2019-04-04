You can easily select between various CNN implementations or create your own, with the CNN simple builder.

_Note_: BlastML will continue add pre-made CNNs

### Select between various pre-made CNNs:
BlastML contains 3 CNNs, a very simple (demo) CNN, ResNet18 and VGG16 implemented using the CNN builder.

```
net.simple().compile().train().evaluate().infer()
```

```
net.vgg16().compile().train().evaluate()
```

```
net.resnet18().compile().train().evaluate()
```

### CNN Builder
This is a demo of a simple CNN using the CNN builder.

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