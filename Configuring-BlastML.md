`cfg = CFG(`
		`project={`
			`'project_name': 'skynet',`
			`'root': '/',`
			`'project_folder': 'project/',`
			`'dataset': 'dataset/',`
			`'train': 'train/',`
			`'inference': 'inference/',`
			`'validation': 'validation/',`
			`'model': 'model/',`
		`},`
		`image={`
			`'width': 224,`
			`'height': 224,`
			`'channels': 3`
		`},`
		`model={`
			`'load_model_embeddings': False,  # strip dropouts and fc layers`
			`'enable_saving': True,`
			`'save_model': True,`
			`'save_weights': True,`
			`'save_history': True,`
			`'save_bottleneck_features': True,`
			`'reset_learn_phase': True`
		`},`
		`hyper_params={`
			`'batch': 32,`
			`'epochs': 1,`
			`'classes': 5,`
			`'class_mode': 'sparse',`
			`'shuffle': False,`
			`'optimizer': 'adam',`
			`'loss_function': 'sparse_categorical_crossentropy',`
			`'compile_metrics': ['accuracy']`
		`},`
		`multithreading={`
			`'enable_multithreading': True,`
			`'threads': 5`
		`},`
		`augmentation={`
			`'train': {`
				`'enable': True,`
				`'featurewise_center': False,`
				`'samplewise_center': False,`
				`'featurewise_std_normalization': False,`
				`'samplewise_std_normalization': False,`
				`'rotation_range': 0,`
				`'width_shift_range': 0.0,`
				`'height_shift_range': 0.0,`
				`'brightness_range': None,`
				`'shear_range': 0.2,`
				`'zoom_range': 0.2,`
				`'channel_shift_range': 0.0,`
				`'fill_mode': 'nearest',`
				`'horizontal_flip': True,`
				`'vertical_flip': True,`
				`'rescale': 1./255`
			`},`
			`'validation': {`
				`'enable': True,`
				`'featurewise_center': False,`
				`'samplewise_center': False,`
				`'featurewise_std_normalization': False,`
				`'samplewise_std_normalization': False,`
				`'rotation_range': 0,`
				`'width_shift_range': 0.0,`
				`'height_shift_range': 0.0,`
				`'brightness_range': None,`
				`'shear_range': 0.2,`
				`'zoom_range': 0.2,`
				`'channel_shift_range': 0.0,`
				`'fill_mode': 'nearest',`
				`'horizontal_flip': True,`
				`'vertical_flip': True,`
				`'rescale': 1./255`
			`}`
		`},`
		`object_detection={`
			`'yolo':{`
				`'cfg': '/project/model/darknet/yolov3-1c.cfg',`
				`'weights': '/project/model/darknet/yolov3.weights',`
				`'training_data': '/project/model/darknet/data/train.txt',`
				`'class_names': '/project/model/darknet/data/classes.txt',`
				`'anchors': '/project/model/darknet/data/anchors.txt',`
				`'log': '/project/model/darknet/data/log',`
				`"score": 0.3,`
				`"iou": 0.45,`
				`"model_image_size": (416, 416),`
				`"gpu_num": 1,`
				`'enable_saving': True,`
				`'save_model': True,`
				`'save_weights': True`
			`}`
		`})`

	`# Create a BlastML instance`
	`net = BlastML(cfg=cfg)`